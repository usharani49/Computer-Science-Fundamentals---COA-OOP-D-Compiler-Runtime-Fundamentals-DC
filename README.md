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



## **Object-Oriented Programming and Design Principles**

### **Lesson 1: Programming paradigms, classes, and objects**

## **What is a programming paradigm?**

A programming paradigm is an approach or style used to write and organize programs.

Two common approaches are:

- Procedural programming
- Object-oriented programming (OOP)

### **Procedural programming**

In procedural programming, you organize your code around functions.

Each function performs a particular task. Data is usually stored separately and passed between functions.

Example:

```
let employeeName = "Rahul";
let employeeSalary = 50000;

function calculateAnnualSalary(salary) {
    return salary * 12;
}

function displayEmployee(name, salary) {
    console.log("Name:", name);
    console.log("Annual Salary:", calculateAnnualSalary(salary));
}

displayEmployee(employeeName, employeeSalary);
```

Output:

```
Name: Rahul
Annual Salary: 600000
```

Here:

- `employeeName` and `employeeSalary` store data.
- `calculateAnnualSalary()` performs a calculation.
- `displayEmployee()` displays employee information.

The data and functions exist separately.

This works well for small programs. As an application grows, managing related data and functions separately becomes harder.

### **Object-oriented programming**

OOP organizes a program around objects.

An object combines:

- Data, which describes the object.
- Methods, which define what the object does.

For example, an employee has:

| Data (properties) | Behavior (methods)      |
| ----------------- | ----------------------- |
| Name              | Display details         |
| Salary            | Calculate annual salary |
| Department        | Update department       |
| Employee ID       | Display employee ID     |

Instead of managing employee data and functions separately, we organize them together.

```
const employee = {
    name: "Rahul",
    salary: 50000,

    calculateAnnualSalary() {
        return this.salary * 12;
    },

    displayDetails() {
        console.log("Name:", this.name);
        console.log("Salary:", this.salary);
    }
};

employee.displayDetails();

console.log(employee.calculateAnnualSalary());
```

Output:

```
Name: Rahul
Salary: 50000
600000
```

Notice two important things:

- `employee` is an object.
- Its properties and methods belong to the same object.

`this` refers to the object using the method. Here, `this.salary` accesses the salary property of `employee`.

## **What is an object?**

An object is an instance that represents something with properties and behavior.

For example:

```
const employee = {
    id: 101,
    name: "Rahul",
    department: "Engineering"
};
```

This object represents one employee.

Its properties are:

- `id`
- `name`
- `department`

You can access them using dot notation:

```
console.log(employee.name);
console.log(employee.department);
```

Output:

```
Rahul
Engineering
```

You can also modify properties:

```
employee.department = "Development";

console.log(employee.department);
```

Output:

```
Development
```

## **What is a class?**

A class is a blueprint used to create objects.

Think of an employee class as a common structure. You can use it to create many employee objects.

**Class: Employee**

**Properties**

`id`, `name`, `salary`

**Methods**

`displayDetails()`, `calculateAnnualSalary()`

**Object 1**

Rahul

ID: 101

Salary: ₹50,000

**Object 2**

Priya

ID: 102

Salary: ₹60,000

One class creates multiple independent objects.

Let's write the class in JavaScript.

```
class Employee {
    constructor(id, name, salary) {
        this.id = id;
        this.name = name;
        this.salary = salary;
    }

    displayDetails() {
        console.log("ID:", this.id);
        console.log("Name:", this.name);
        console.log("Salary:", this.salary);
    }

    calculateAnnualSalary() {
        return this.salary * 12;
    }
}

const employee1 = new Employee(101, "Rahul", 50000);
const employee2 = new Employee(102, "Priya", 60000);

employee1.displayDetails();

console.log(employee1.calculateAnnualSalary());

employee2.displayDetails();

console.log(employee2.calculateAnnualSalary());
```

Output:

```
ID: 101
Name: Rahul
Salary: 50000
600000
ID: 102
Name: Priya
Salary: 60000
720000
```

Let's understand every part.

### **The class declaration**

```
class Employee {
```

- `class` is the JavaScript keyword used to define a class.
- `Employee` is the class name.
- The class describes the structure and behavior of employee objects.

### **The constructor**

```
constructor(id, name, salary) {
    this.id = id;
    this.name = name;
    this.salary = salary;
}
```

A constructor is a special method that runs automatically when you create an object using `new`.

For example:

```
const employee1 = new Employee(101, "Rahul", 50000);
```

JavaScript calls the constructor with:

```
id = 101
name = "Rahul"
salary = 50000
```

Then these assignments run:

```
this.id = id;
this.name = name;
this.salary = salary;
```

The values become properties of the newly created object.

Important distinction:

- `id`, `name`, and `salary` are constructor parameters.
- `this.id`, `this.name`, and `this.salary` are object properties.

### **What is&#x20;**`new`**?**

The `new` keyword creates a new object using a class.

```
const employee1 = new Employee(101, "Rahul", 50000);
```

Conceptually, JavaScript:

- Creates a new object.
- Connects it to the class's prototype.
- Runs the constructor with the supplied arguments.
- Returns the new object.

You don't need to create the object manually.

### **What are instance methods?**

```
displayDetails() {
    console.log("Name:", this.name);
}
```

A method is a function defined inside a class.

An instance method is called using an object created from that class.

```
employee1.displayDetails();
```

Here, `this` refers to `employee1`.

When you call:

```
employee2.displayDetails();
```

`this` refers to `employee2` instead.

The same method works with different objects.

## **Class vs object vs instance**

These terms are closely related.

| Term        | Meaning                                          |
| ----------- | ------------------------------------------------ |
| Class       | Blueprint for creating objects                   |
| Object      | A collection of properties and behavior          |
| Instance    | An object created from a particular class        |
| Property    | Data belonging to an object                      |
| Method      | Function belonging to an object or class         |
| Constructor | Special method used to initialize a new instance |

For example:

```
class Employee {
    constructor(name) {
        this.name = name;
    }
}

const employee1 = new Employee("Rahul");
const employee2 = new Employee("Priya");
```

- `Employee` is the class.
- `employee1` and `employee2` are objects.
- Both are instances of `Employee`.
- Each instance has its own `name` property.

Changing one object's property does not change the other:

```
employee1.name = "Amit";

console.log(employee1.name);
console.log(employee2.name);
```

Output:

```
Amit
Priya
```

Each instance maintains its own state.

## **Object literal vs class**

You have seen both approaches. When should you use each?

| Object literal                              | Class                                         |
| ------------------------------------------- | --------------------------------------------- |
| Creates an individual object directly       | Defines a reusable blueprint                  |
| Suitable for simple data structures         | Useful for creating many similar objects      |
| Properties and methods are defined directly | Common structure and methods are defined once |
| No constructor required                     | Constructor often initializes instance data   |

Example of an object literal:

```
const employee = {
    name: "Rahul",
    salary: 50000
};
```

Example using a class:

```
class Employee {
    constructor(name, salary) {
        this.name = name;
        this.salary = salary;
    }
}

const employee1 = new Employee("Rahul", 50000);
const employee2 = new Employee("Priya", 60000);
```

Use an object literal when you need a simple individual object.

Use a class when you need a reusable structure for multiple instances with shared behavior.

Neither approach is automatically better. Choose based on the problem.

## **How does TypeScript define a class?**

TypeScript uses JavaScript classes and adds type annotations.

First, look at the JavaScript version again:

```
class Employee {
    constructor(id, name, salary) {
        this.id = id;
        this.name = name;
        this.salary = salary;
    }
}
```

Now the TypeScript version:

```
class Employee {
    id: number;
    name: string;
    salary: number;

    constructor(id: number, name: string, salary: number) {
        this.id = id;
        this.name = name;
        this.salary = salary;
    }

    calculateAnnualSalary(): number {
        return this.salary * 12;
    }
}

const employee1 = new Employee(101, "Rahul", 50000);

console.log(employee1.calculateAnnualSalary());
```

Output:

```
600000
```

What's new?

```
id: number;
name: string;
salary: number;
```

These declarations specify the types of the class properties.

```
constructor(id: number, name: string, salary: number)
```

These specify the types of constructor parameters.

```
calculateAnnualSalary(): number
```

This specifies the method's return type.

TypeScript checks these types during development and compilation. The resulting JavaScript does not retain TypeScript's type annotations.

For example, this produces a TypeScript error:

```
const employee1 = new Employee("101", "Rahul", 50000);
```

The first argument must be a number, not a string.

## **Important interview questions with answers**

### **What is OOP?**

OOP is a programming paradigm that organizes code around objects. Objects combine data and behavior.

### **What is the difference between a class and an object?**

A class defines a reusable structure. An object is an instance created using that structure.

### **What is an instance?**

An instance is an object created from a class.

For example:

```
const employee1 = new Employee(101, "Rahul", 50000);
```

`employee1` is an instance of `Employee`.

### **What is a constructor?**

A constructor is a special class method that runs when a new instance is created. It initializes the object's properties.

### **What does&#x20;**`this`**&#x20;mean in a class?**

`this` refers to the object associated with the current method call. In an instance method called through `employee1`, `this` normally refers to `employee1`.

### **Can a class create multiple objects?**

Yes. You can create multiple independent instances from one class.

```
const employee1 = new Employee(101, "Rahul", 50000);
const employee2 = new Employee(102, "Priya", 60000);
```

### **Does JavaScript support classes?**

Yes. JavaScript supports class syntax. JavaScript classes use prototype-based inheritance internally.

### **Is TypeScript a separate runtime?**

No. TypeScript is a superset of JavaScript that adds static type checking. TypeScript code is compiled into JavaScript for execution.

# **OOP Lesson 2: Encapsulation and Access Control**

## **What is encapsulation?**

Encapsulation is one of the four fundamental principles of OOP.

It means combining an object's data and related methods into one unit, while controlling how other parts of the program access and modify that data.

Consider a bank account.

It has:

- Account holder name.
- Account balance.
- Deposit operation.
- Withdrawal operation.

Should another part of the application directly change the balance to any value?

For example:

```
account.balance = -50000;
```

This creates a problem. A bank account should not have a negative balance unless the system explicitly supports overdrafts.

Encapsulation helps protect the object's data from invalid changes.

Instead of allowing direct modification, we provide controlled methods such as `deposit()` and `withdraw()`.

## **Without encapsulation**

Consider this JavaScript object:

```
const account = {
    holder: "Rahul",
    balance: 10000
};

account.balance = -50000;

console.log(account.balance);
```

Output:

```
-50000
```

There is no validation.

Any part of the application can modify the balance.

## **With encapsulation**

Let's create a class that controls access to its balance.

```
class BankAccount {
    constructor(holder, balance) {
        this.holder = holder;
        this.balance = balance;
    }

    deposit(amount) {
        if (amount <= 0) {
            console.log("Invalid deposit amount");
            return;
        }

        this.balance += amount;
    }

    withdraw(amount) {
        if (amount <= 0) {
            console.log("Invalid withdrawal amount");
            return;
        }

        if (amount > this.balance) {
            console.log("Insufficient balance");
            return;
        }

        this.balance -= amount;
    }

    displayBalance() {
        console.log("Balance:", this.balance);
    }
}

const account = new BankAccount("Rahul", 10000);

account.deposit(2000);
account.withdraw(3000);
account.displayBalance();
```

Output:

```
Balance: 9000
```

The balance changes through controlled methods.

However, notice something important: `account.balance` is still publicly accessible. Another part of the program can still modify it directly.

We need access control to protect it properly.

## **Access modifiers**

Access modifiers define where class properties and methods are accessible.

TypeScript provides three main access modifiers:

| Modifier    | Access                                                   |
| ----------- | -------------------------------------------------------- |
| `public`    | Accessible from anywhere                                 |
| `private`   | Accessible only inside the declaring class               |
| `protected` | Accessible inside the declaring class and its subclasses |

Let's understand each one.

### **Public**

A public member is accessible from anywhere.

```
class Employee {
    public name: string;

    constructor(name: string) {
        this.name = name;
    }
}

const employee = new Employee("Rahul");

console.log(employee.name);

employee.name = "Amit";

console.log(employee.name);
```

Output:

```
Rahul
Amit
```

The `public` modifier is also the default in TypeScript classes.

So this:

```
name: string;
```

is equivalent to:

```
public name: string;
```

### **Private**

A private member is accessible only inside the class where it is declared.

```
class BankAccount {
    private balance: number;

    constructor(balance: number) {
        this.balance = balance;
    }

    displayBalance(): void {
        console.log(this.balance);
    }
}

const account = new BankAccount(10000);

account.displayBalance();
```

Output:

```
10000
```

But this produces a TypeScript error:

```
console.log(account.balance);
```

Why?

Because `balance` is private.

Only methods inside `BankAccount` are allowed to access it.

### **Protected**

A protected member is accessible inside its own class and its subclasses.

First, what is a subclass?

A subclass is a class that inherits properties and methods from another class.

We'll study inheritance in detail later. For now, understand this example:

```
class Employee {
    protected salary: number;

    constructor(salary: number) {
        this.salary = salary;
    }
}

class Manager extends Employee {
    displaySalary(): void {
        console.log(this.salary);
    }
}

const manager = new Manager(80000);

manager.displaySalary();
```

Output:

```
80000
```

`Manager` can access `salary` because it inherits from `Employee`.

But this produces a TypeScript error:

```
console.log(manager.salary);
```

The property is protected, so it isn't accessible directly outside the class hierarchy.

### **Compare all three**

| Access location        | Public | Protected | Private |
| ---------------------- | ------ | --------- | ------- |
| Inside declaring class | Yes    | Yes       | Yes     |
| Inside subclass        | Yes    | Yes       | No      |
| Outside the class      | Yes    | No        | No      |

Important: TypeScript's `private` and `protected` are primarily compile-time restrictions. They do not provide the same runtime privacy as JavaScript's `#private` fields.

## **JavaScript private fields using&#x20;**`#`

JavaScript supports native private class fields using the `#` symbol.

Example:

```
class BankAccount {
    #balance;

    constructor(balance) {
        this.#balance = balance;
    }

    displayBalance() {
        console.log("Balance:", this.#balance);
    }

    deposit(amount) {
        if (amount <= 0) {
            console.log("Invalid amount");
            return;
        }

        this.#balance += amount;
    }
}

const account = new BankAccount(10000);

account.deposit(2000);
account.displayBalance();
```

Output:

```
Balance: 12000
```

This is not allowed:

```
console.log(account.#balance);
```

It causes a syntax error because private fields are accessible only inside the class body.

The `#balance` field has runtime privacy.

### **TypeScript&#x20;**`private`**&#x20;vs JavaScript&#x20;**`#private`

| Feature                    | TypeScript `private` | JavaScript `#private`      |
| -------------------------- | -------------------- | -------------------------- |
| Checked during development | Yes                  | Yes, by JavaScript syntax  |
| Runtime privacy            | No                   | Yes                        |
| Direct external access     | TypeScript error     | Runtime syntax restriction |
| Available in JavaScript    | No, as a TS modifier | Yes                        |

TypeScript also supports JavaScript's `#private` syntax.

```
class BankAccount {
    #balance: number;

    constructor(balance: number) {
        this.#balance = balance;
    }

    getBalance(): number {
        return this.#balance;
    }
}
```

Here:

- `#balance` provides runtime privacy.
- `: number` provides TypeScript type checking.

## **Getters and setters**

Sometimes you need controlled access to a private property.

For this, you use getters and setters.

- A getter reads a value.
- A setter changes a value after applying validation.

Let's start with a simple example.

```
class Employee {
    private _salary: number;

    constructor(salary: number) {
        this._salary = salary;
    }

    get salary(): number {
        return this._salary;
    }

    set salary(value: number) {
        if (value < 0) {
            console.log("Salary cannot be negative");
            return;
        }

        this._salary = value;
    }
}

const employee = new Employee(50000);

console.log(employee.salary);

employee.salary = 60000;

console.log(employee.salary);

employee.salary = -1000;

console.log(employee.salary);
```

Output:

```
50000
60000
Salary cannot be negative
60000
```

Understand the syntax:

### **Getter**

```
get salary(): number {
    return this._salary;
}
```

A getter allows you to read the private `_salary` property.

You access it like a normal property:

```
console.log(employee.salary);
```

You do not write:

```
employee.salary();
```

A getter looks like a property when accessed.

### **Setter**

```
set salary(value: number) {
    if (value < 0) {
        console.log("Salary cannot be negative");
        return;
    }

    this._salary = value;
}
```

A setter controls how a value is updated.

You use normal assignment syntax:

```
employee.salary = 60000;
```

The setter automatically runs.

The underscore in `_salary` is a naming convention. It does not make the property private. The `private` modifier does that.

## **Practical example: Complete Bank Account class**

Let's combine the concepts.

```
class BankAccount {
    private _balance: number;

    constructor(
        public readonly accountNumber: string,
        public readonly holder: string,
        initialBalance: number
    ) {
        if (initialBalance < 0) {
            throw new Error("Initial balance cannot be negative");
        }

        this._balance = initialBalance;
    }

    get balance(): number {
        return this._balance;
    }

    deposit(amount: number): void {
        if (amount <= 0) {
            throw new Error("Deposit must be greater than zero");
        }

        this._balance += amount;
    }

    withdraw(amount: number): void {
        if (amount <= 0) {
            throw new Error("Withdrawal must be greater than zero");
        }

        if (amount > this._balance) {
            throw new Error("Insufficient balance");
        }

        this._balance -= amount;
    }
}

const account = new BankAccount(
    "ACC101",
    "Rahul",
    10000
);

account.deposit(5000);
account.withdraw(2000);

console.log(account.accountNumber);
console.log(account.holder);
console.log(account.balance);
```

Output:

```
ACC101
Rahul
13000
```

Let's understand two additional concepts.

### **Readonly**

```
public readonly accountNumber: string
```

`readonly` means the property can be assigned during initialization but cannot be reassigned afterward.

For example:

```
account.accountNumber = "ACC202";
```

TypeScript reports an error.

This is useful for values such as:

- Employee IDs.
- Account numbers.
- Order IDs.
- Creation timestamps.

Note that `readonly` is a TypeScript restriction. It does not automatically freeze the object at runtime.

### **Parameter properties**

Look at this constructor:

```
constructor(
    public readonly accountNumber: string,
    public readonly holder: string,
    initialBalance: number
)
```

TypeScript allows access modifiers inside constructor parameters.

This is shorthand for declaring properties and assigning them:

```
class BankAccount {
    public readonly accountNumber: string;
    public readonly holder: string;
    private _balance: number;

    constructor(
        accountNumber: string,
        holder: string,
        initialBalance: number
    ) {
        this.accountNumber = accountNumber;
        this.holder = holder;
        this._balance = initialBalance;
    }
}
```

Both approaches create the same kind of class properties.

## **Why is encapsulation important?**

Consider an employee management application.

Without encapsulation:

- Any component might directly modify an employee's salary.
- Invalid values might enter your application.
- Business rules become scattered across multiple files.
- Debugging becomes harder.

With encapsulation:

- Salary updates go through controlled operations.
- Validation stays in one place.
- The object's internal state remains protected.
- Changes become easier to maintain.

Encapsulation does not mean making every property private. Choose access levels based on the rules of your application.

## **Interview questions and answers**

### **What is encapsulation?**

Encapsulation combines data and related methods inside a class and controls access to its internal state.

### **Why do we use encapsulation?**

To protect data, enforce validation rules, reduce unintended modifications, and make code easier to maintain.

### **What is the difference between private and protected?**

`private` allows access only inside the declaring class.

`protected` allows access inside the declaring class and its subclasses.

### **Can a private property be accessed through a getter?**

Yes. A getter defined inside the class can read the private property and expose its value in a controlled way.

### **Are getters and setters always necessary?**

No. Use them when you need validation, computed values, or controlled access. Avoid adding them when direct property access is sufficient.

### **Does JavaScript support private properties?**

Yes. JavaScript supports private fields using `#`.

Example:

```
class Example {
    #value = 10;

    getValue() {
        return this.#value;
    }
}
```

### **What happens if a setter receives an invalid value?**

The setter can reject the value, leave the existing property unchanged, or throw an error. The choice depends on the application's requirements.

### **What is the difference between&#x20;**`readonly`**&#x20;and&#x20;**`private`**?**

- `readonly` prevents reassignment after initialization.
- `private` restricts access to a member.

A property can be both:

```
private readonly id: number;
```

### **Is encapsulation the same as data hiding?**

They are related, but not identical.

- Encapsulation groups data and behavior and controls access.
- Data hiding restricts access to internal implementation details.

Data hiding is one part of encapsulation.

# **OOP Lesson 3: Abstraction**

## **What is abstraction?**

Abstraction is one of the four fundamental principles of OOP.

Abstraction means hiding unnecessary implementation details and exposing only the essential operations that someone needs to use.

Consider an ATM.

When you withdraw money, you:

- Insert your card.
- Enter your PIN.
- Enter the withdrawal amount.
- Receive your money.

You don't need to understand:

- How the ATM communicates with the bank server.
- How the bank verifies your balance.
- How the transaction is processed internally.
- How the cash dispenser releases notes.

You interact with a simple interface. The complex implementation stays hidden.

This is abstraction.

## **Why do we need abstraction?**

Imagine you are building an application with multiple payment methods:

- Credit card.
- UPI.
- Net banking.

Each payment method has a different internal implementation.

However, the application needs a common operation:

```
processPayment(amount)
```

The application should not need to understand every internal payment detail.

It should simply request a payment. Each payment method handles its own implementation.

## **Abstraction using JavaScript**

JavaScript does not have a dedicated `interface` or `abstract class` keyword.

However, you can implement abstraction using classes and common method structures.

Consider this example:

```
class CreditCardPayment {
    pay(amount) {
        console.log(`Processing credit card payment of ₹${amount}`);
        this.validateCard();
        this.processTransaction(amount);
    }

    validateCard() {
        console.log("Validating card details");
    }

    processTransaction(amount) {
        console.log("Processing transaction:", amount);
    }
}

const payment = new CreditCardPayment();

payment.pay(2000);
```

Output:

```
Processing credit card payment of ₹2000
Validating card details
Processing transaction: 2000
```

The user of the class only needs to call:

```
payment.pay(2000);
```

The internal steps are handled by the class.

The `pay()` method provides a simpler operation while hiding the implementation details.

This is abstraction through class design.

## **Abstraction using TypeScript interfaces**

TypeScript provides interfaces to describe the structure that a class or object must follow.

An interface defines a contract.

It describes what operations must be available, without defining how those operations work.

Let's understand this step by step.

### **What is an interface?**

An interface specifies the properties and methods an object must have to satisfy a particular type.

Example:

```
interface Payment {
    pay(amount: number): void;
}
```

This interface says:

Any object that claims to follow the `Payment` contract must provide a `pay()` method that:

- Accepts a number.
- Returns nothing, represented by `void`.

The interface does not provide the actual payment implementation.

### **Implementing an interface**

Now let's create a credit card payment class.

```
interface Payment {
    pay(amount: number): void;
}

class CreditCardPayment implements Payment {
    pay(amount: number): void {
        console.log(`Credit card payment: ₹${amount}`);
    }
}

const payment = new CreditCardPayment();

payment.pay(2000);
```

Output:

```
Credit card payment: ₹2000
```

Understand the important parts:

```
interface Payment
```

Defines the contract.

```
class CreditCardPayment implements Payment
```

Declares that the class follows the `Payment` contract.

```
pay(amount: number): void
```

Provides the actual implementation.

If you forget to implement the required method, TypeScript reports an error.

For example:

```
class CreditCardPayment implements Payment {
    // Missing pay() method
}
```

TypeScript reports an error because the class does not satisfy the interface.

## **Multiple classes can implement the same interface**

This is where interfaces become useful.

Consider three payment methods:

```
interface Payment {
    pay(amount: number): void;
}

class CreditCardPayment implements Payment {
    pay(amount: number): void {
        console.log(`Credit card payment: ₹${amount}`);
    }
}

class UpiPayment implements Payment {
    pay(amount: number): void {
        console.log(`UPI payment: ₹${amount}`);
    }
}

class NetBankingPayment implements Payment {
    pay(amount: number): void {
        console.log(`Net banking payment: ₹${amount}`);
    }
}
```

All three classes follow the same contract.

But each class has its own implementation.

Now let's create a function that accepts any payment implementation.

```
function checkout(payment: Payment, amount: number): void {
    payment.pay(amount);
}

const creditCard = new CreditCardPayment();
const upi = new UpiPayment();
const netBanking = new NetBankingPayment();

checkout(creditCard, 2000);
checkout(upi, 1500);
checkout(netBanking, 3000);
```

Output:

```
Credit card payment: ₹2000
UPI payment: ₹1500
Net banking payment: ₹3000
```

Notice something important.

The `checkout()` function does not know how each payment method works.

It only knows that the supplied object provides a `pay()` method.

This is abstraction.

The function depends on the contract rather than the internal implementation of a particular payment class.

## **Abstraction using abstract classes**

TypeScript also provides abstract classes.

An abstract class is a class designed to serve as a base for other classes.

You cannot create an instance of an abstract class directly.

It can contain:

- Implemented methods.
- Abstract methods.
- Properties.
- Constructors.

An abstract method declares what a subclass must implement, without providing its implementation.

### **Example**

```
abstract class Payment {
    abstract pay(amount: number): void;

    displayMessage(): void {
        console.log("Payment process started");
    }
}
```

Here:

```
abstract class Payment
```

Declares an abstract class.

```
abstract pay(amount: number): void;
```

Declares an abstract method.

It has no method body.

```
displayMessage(): void {
    console.log("Payment process started");
}
```

This is a normal method with an implementation.

### **Extending an abstract class**

Now let's create a UPI payment class.

```
abstract class Payment {
    abstract pay(amount: number): void;

    displayMessage(): void {
        console.log("Payment process started");
    }
}

class UpiPayment extends Payment {
    pay(amount: number): void {
        console.log(`UPI payment: ₹${amount}`);
    }
}

const payment = new UpiPayment();

payment.displayMessage();
payment.pay(2000);
```

Output:

```
Payment process started
UPI payment: ₹2000
```

The subclass must implement the inherited abstract method.

This is invalid:

```
const payment = new Payment();
```

TypeScript reports an error because you cannot instantiate an abstract class.

## **Interface vs abstract class**

Both interfaces and abstract classes help define a common structure. However, they serve different purposes.

| Feature                               | Interface                                | Abstract class             |
| ------------------------------------- | ---------------------------------------- | -------------------------- |
| Defines a contract                    | Yes                                      | Yes                        |
| Contains implemented instance methods | No                                       | Yes                        |
| Contains abstract methods             | Method declarations                      | Yes                        |
| Has a constructor                     | No                                       | Yes                        |
| Can contain instance state            | Property declarations, not runtime state | Yes                        |
| Direct instantiation                  | No                                       | No                         |
| A class can implement or extend       | Multiple interfaces                      | Only one class             |
| Exists at runtime                     | No                                       | Yes, as a JavaScript class |

### **When should you use an interface?**

Use an interface when you want to define a contract without requiring classes to share an implementation.

Example:

```
interface Printable {
    print(): void;
}

interface Downloadable {
    download(): void;
}

class Report implements Printable, Downloadable {
    print(): void {
        console.log("Printing report");
    }

    download(): void {
        console.log("Downloading report");
    }
}
```

One class implements two interfaces.

### **When should you use an abstract class?**

Use an abstract class when related subclasses need to share common state or implemented behavior.

Example:

```
abstract class Employee {
    constructor(public name: string) {}

    displayName(): void {
        console.log(this.name);
    }

    abstract calculateSalary(): number;
}

class Developer extends Employee {
    calculateSalary(): number {
        return 60000;
    }
}

const developer = new Developer("Rahul");

developer.displayName();
console.log(developer.calculateSalary());
```

Output:

```
Rahul
60000
```

The `Employee` class provides shared behavior. `Developer` supplies the specific salary calculation.

## **Encapsulation vs abstraction**

This is a common interview question.

Both concepts hide internal details, but they solve different problems.

| Encapsulation                                      | Abstraction                                            |
| -------------------------------------------------- | ------------------------------------------------------ |
| Protects an object's internal state                | Hides implementation complexity                        |
| Controls access to data                            | Exposes essential operations                           |
| Uses access modifiers, private fields, and methods | Uses interfaces, abstract classes, and simplified APIs |
| Focuses on how data is accessed and protected      | Focuses on what functionality is exposed               |

Consider a bank account:

Encapsulation:

```
class BankAccount {
    private balance = 10000;

    deposit(amount: number): void {
        if (amount > 0) {
            this.balance += amount;
        }
    }
}
```

The balance is protected from direct modification.

Abstraction:

```
interface BankingService {
    deposit(amount: number): void;
    withdraw(amount: number): void;
}
```

The interface exposes the operations available to the user without specifying how the banking system performs them internally.

In simple terms:

- Encapsulation protects internal data.
- Abstraction hides implementation details.

## **Important TypeScript detail: Interfaces disappear at runtime**

Consider:

```
interface Payment {
    pay(amount: number): void;
}
```

TypeScript uses this interface for type checking.

When TypeScript compiles the code into JavaScript, the interface is removed.

Why?

Because JavaScript does not have a native interface construct.

An abstract class, on the other hand, becomes a JavaScript class.

This distinction matters when you work with runtime code, debugging, and TypeScript compilation.

## **Interview questions with answers**

### **What is abstraction?**

Abstraction hides implementation details and exposes only the essential functionality required by the user of a component.

### **What is the difference between abstraction and encapsulation?**

Abstraction hides implementation complexity. Encapsulation protects internal state and controls access to it.

### **How do you achieve abstraction in TypeScript?**

Primarily through interfaces and abstract classes.

### **Can you instantiate an abstract class?**

No. You must create a concrete subclass and instantiate that subclass.

### **Can an abstract class have a constructor?**

Yes. Its constructor runs when a concrete subclass is instantiated.

### **Can an abstract class contain normal methods?**

Yes. It can contain both implemented methods and abstract methods.

### **Can a TypeScript class implement multiple interfaces?**

Yes.

```
class Report implements Printable, Downloadable {
    // Implement required methods
}
```

### **Can a TypeScript class extend multiple classes?**

No. A class can extend only one class. It can implement multiple interfaces.

### **Do interfaces exist in JavaScript at runtime?**

No. TypeScript removes interfaces during compilation.

### **Why should application code depend on an interface instead of a specific class?**

It reduces dependency on a particular implementation. You can replace one implementation with another as long as it follows the same contract.

For example, a checkout function that accepts `Payment` can work with credit card, UPI, or net banking implementations.

# **OOP Lesson 4: Inheritance**

## **What is inheritance?**

Inheritance is one of the four fundamental principles of OOP.

Inheritance allows one class to acquire properties and methods from another class.

It helps you reuse existing code instead of writing the same functionality repeatedly.

Consider an Employee Management System.

You have different types of employees:

- Developer
- Manager
- Tester

All employees share common information:

- Employee ID
- Name
- Department
- Display employee details

But each employee type also has specific behavior.

For example:

- A Developer writes code.
- A Manager manages a team.
- A Tester tests software.

Instead of writing common employee functionality separately in all three classes, you create a common parent class called `Employee`.

The other classes inherit from it.

## **Parent class and child class**

Two important terms:

- Parent class: The class whose properties and methods are inherited.
- Child class: The class that inherits from the parent class.

Other names:

| Term         | Alternative name        |
| ------------ | ----------------------- |
| Parent class | Base class, superclass  |
| Child class  | Derived class, subclass |

Structure:

```
             Employee
                 |
       ---------------------
       |         |         |
   Developer  Manager   Tester
```

`Employee` contains common functionality.

Each child class contains its own specific functionality.

## **Inheritance using JavaScript**

Let's build this step by step.

### **Create the parent class**

```
class Employee {
    constructor(id, name, department) {
        this.id = id;
        this.name = name;
        this.department = department;
    }

    displayDetails() {
        console.log("ID:", this.id);
        console.log("Name:", this.name);
        console.log("Department:", this.department);
    }
}
```

This class contains common employee properties and behavior.

### **Create a child class**

JavaScript uses the `extends` keyword to inherit from another class.

```
class Developer extends Employee {
    writeCode() {
        console.log(this.name, "is writing code");
    }
}
```

Here:

```
class Developer extends Employee
```

means `Developer` inherits from `Employee`.

The `Developer` class automatically gets:

- `id`
- `name`
- `department`
- `displayDetails()`

It also has its own method:

\- `writeCode()`

### **Create an object**

```
const developer = new Developer(
    101,
    "Rahul",
    "Engineering"
);

developer.displayDetails();
developer.writeCode();
```

Output:

```
ID: 101
Name: Rahul
Department: Engineering
Rahul is writing code
```

Notice something important.

We didn't define `displayDetails()` inside `Developer`.

It inherited the method from `Employee`.

This is code reuse through inheritance.

## **What is&#x20;**`super`**?**

Now suppose the child class needs its own constructor.

For example, a developer has an additional property called `programmingLanguage`.

```
class Developer extends Employee {
    constructor(id, name, department, programmingLanguage) {
        super(id, name, department);

        this.programmingLanguage = programmingLanguage;
    }

    writeCode() {
        console.log(
            this.name,
            "writes",
            this.programmingLanguage
        );
    }
}
```

Let's understand `super()`.

```
super(id, name, department);
```

`super()` calls the parent class constructor.

The parent constructor initializes:

```
this.id = id;
this.name = name;
this.department = department;
```

Then the child constructor initializes:

```
this.programmingLanguage = programmingLanguage;
```

So the child receives both inherited and its own properties.

Important JavaScript rule:

When a derived class defines a constructor, it must call `super()` before accessing `this`.

Otherwise, JavaScript throws a reference error.

### **Complete example**

```
class Employee {
    constructor(id, name, department) {
        this.id = id;
        this.name = name;
        this.department = department;
    }

    displayDetails() {
        console.log("ID:", this.id);
        console.log("Name:", this.name);
        console.log("Department:", this.department);
    }
}

class Developer extends Employee {
    constructor(id, name, department, language) {
        super(id, name, department);

        this.language = language;
    }

    writeCode() {
        console.log(
            this.name,
            "is writing",
            this.language,
            "code"
        );
    }
}

const developer = new Developer(
    101,
    "Rahul",
    "Engineering",
    "JavaScript"
);

developer.displayDetails();
developer.writeCode();
```

Output:

```
ID: 101
Name: Rahul
Department: Engineering
Rahul is writing JavaScript code
```

## **Can a child class override a parent method?**

Yes.

This is called method overriding.

Method overriding happens when a child class provides its own implementation of a method inherited from the parent class.

Example:

```
class Employee {
    displayRole() {
        console.log("I am an employee");
    }
}

class Developer extends Employee {
    displayRole() {
        console.log("I am a developer");
    }
}

const employee = new Employee();
const developer = new Developer();

employee.displayRole();
developer.displayRole();
```

Output:

```
I am an employee
I am a developer
```

The child class replaces the inherited method behavior for its instances.

The parent method still exists. You can explicitly call it using `super`.

## **Calling a parent method using&#x20;**`super`

```
class Employee {
    displayRole() {
        console.log("I am an employee");
    }
}

class Developer extends Employee {
    displayRole() {
        super.displayRole();

        console.log("I am a developer");
    }
}

const developer = new Developer();

developer.displayRole();
```

Output:

```
I am an employee
I am a developer
```

Here:

```
super.displayRole();
```

calls the parent's implementation.

This is useful when the child wants to extend the parent's behavior rather than completely replace it.

## **Inheritance in TypeScript**

The syntax is almost identical. TypeScript adds type annotations and access modifiers.

```
class Employee {
    constructor(
        public id: number,
        public name: string,
        protected department: string
    ) {}

    displayDetails(): void {
        console.log("ID:", this.id);
        console.log("Name:", this.name);
        console.log("Department:", this.department);
    }
}

class Developer extends Employee {
    constructor(
        id: number,
        name: string,
        department: string,
        public language: string
    ) {
        super(id, name, department);
    }

    writeCode(): void {
        console.log(
            this.name,
            "is writing",
            this.language,
            "code"
        );
    }
}

const developer = new Developer(
    101,
    "Rahul",
    "Engineering",
    "JavaScript"
);

developer.displayDetails();
developer.writeCode();
```

Output:

```
ID: 101
Name: Rahul
Department: Engineering
Rahul is writing JavaScript code
```

Notice:

```
protected department: string
```

The `department` property is accessible inside `Employee` and its subclasses.

It cannot be accessed directly from outside:

```
console.log(developer.department);
```

This produces a TypeScript error.

However, the inherited `displayDetails()` method can access it because that method belongs to the parent class.

## **Types of inheritance**

There are several commonly discussed inheritance structures.

### **Single inheritance**

One child class inherits from one parent class.

```
Employee
    |
 Developer
```

Example:

```
class Employee {}

class Developer extends Employee {}
```

### **Multilevel inheritance**

A class inherits from a child class, forming a chain.

```
Employee
    |
 Developer
    |
 SeniorDeveloper
```

Example:

```
class Employee {
    displayEmployee() {
        console.log("Employee details");
    }
}

class Developer extends Employee {
    writeCode() {
        console.log("Writing code");
    }
}

class SeniorDeveloper extends Developer {
    reviewCode() {
        console.log("Reviewing code");
    }
}

const senior = new SeniorDeveloper();

senior.displayEmployee();
senior.writeCode();
senior.reviewCode();
```

Output:

```
Employee details
Writing code
Reviewing code
```

`SeniorDeveloper` inherits methods from both `Developer` and `Employee` through the inheritance chain.

### **Hierarchical inheritance**

Multiple child classes inherit from one parent class.

```
          Employee
          /      \
     Developer   Manager
```

Example:

```
class Employee {
    displayDetails() {
        console.log("Employee details");
    }
}

class Developer extends Employee {}

class Manager extends Employee {}
```

Both child classes inherit `displayDetails()`.

### **Multiple inheritance**

Multiple inheritance means one class inherits directly from multiple parent classes.

JavaScript and TypeScript do not support multiple class inheritance.

This is invalid:

```
class Developer extends Employee, Person {}
```

However, TypeScript supports implementing multiple interfaces.

```
interface Coder {
    writeCode(): void;
}

interface Reviewer {
    reviewCode(): void;
}

class Developer implements Coder, Reviewer {
    writeCode(): void {
        console.log("Writing code");
    }

    reviewCode(): void {
        console.log("Reviewing code");
    }
}
```

A class can also use composition to combine functionality from multiple objects. We'll study that separately.

## **Method overriding vs method overloading**

These terms are often confused in interviews.

### **Method overriding**

A child class provides a new implementation of a parent class method.

```
class Employee {
    display() {
        console.log("Employee");
    }
}

class Manager extends Employee {
    display() {
        console.log("Manager");
    }
}
```

The child overrides the parent's method.

### **Method overloading**

Method overloading means defining multiple method signatures with the same name but different parameter lists.

For example, in languages such as Java:

```
int add(int a, int b)
double add(double a, double b)
```

JavaScript does not support traditional method overloading by parameter signature.

If you define a method twice in the same class, the later definition replaces the earlier one.

TypeScript supports overload signatures, but they compile to one JavaScript implementation.

Example:

```
class Calculator {
    add(a: number, b: number): number;
    add(a: string, b: string): string;

    add(a: number | string, b: number | string): number | string {
        if (typeof a === "number" && typeof b === "number") {
            return a + b;
        }

        if (typeof a === "string" && typeof b === "string") {
            return a + b;
        }

        throw new Error("Invalid arguments");
    }
}

const calculator = new Calculator();

console.log(calculator.add(10, 20));
console.log(calculator.add("Hello ", "World"));
```

Output:

```
30
Hello World
```

The first two declarations are overload signatures. The final method contains the actual implementation.

## **When should you use inheritance?**

Inheritance works well when there is a genuine "is-a" relationship.

Examples:

- A Developer is an Employee.
- A Manager is an Employee.
- A Dog is an Animal.
- A SavingsAccount is a BankAccount.

It helps when:

- Multiple classes share common behavior.
- The parent class represents a meaningful general concept.
- Child classes can safely be used wherever the parent type is expected.

Avoid inheritance when you are using it only to share a few unrelated methods.

## **A key design principle: Liskov Substitution Principle**

This is the L in SOLID. We'll study SOLID in depth later.

For now, understand its basic idea:

A child class should be usable wherever its parent class is expected without breaking the program's expected behavior.

Consider:

```
class Employee {
    calculateSalary() {
        return 50000;
    }
}

class Manager extends Employee {
    calculateSalary() {
        return 80000;
    }
}

function printSalary(employee) {
    console.log(employee.calculateSalary());
}

printSalary(new Employee());
printSalary(new Manager());
```

Output:

```
50000
80000
```

Both objects satisfy the expected behavior of `Employee`.

But inheritance becomes problematic if a child class violates the expectations of its parent.

For example, if a child overrides a method and throws an error whenever the parent method is called, it might break code that expects a normal employee.

The key lesson: inheritance should preserve the parent's behavioral contract.

## **Common inheritance mistakes**

- Forgetting `super()` in a child constructor.
- Calling `this` before `super()` in a derived constructor.
- Creating deep inheritance chains without a clear reason.
- Using inheritance only to reuse unrelated code.
- Overriding methods in ways that break expected behavior.
- Making too many members public when they should be protected or private.

## **Interview questions with answers**

### **What is inheritance?**

Inheritance allows a child class to acquire properties and methods from a parent class.

### **Why do we use inheritance?**

To reuse common functionality, reduce duplication, and represent meaningful relationships between classes.

### **What is the difference between&#x20;**`extends`**&#x20;and&#x20;**`implements`**?**

- `extends` inherits from a class.
- `implements` requires a class to satisfy an interface contract.

### **What is the purpose of&#x20;**`super()`**?**

It calls the parent class constructor and initializes the inherited portion of the child object.

### **Can a child class override a parent method?**

Yes. The child provides its own implementation of the inherited method.

### **Can we call the parent method after overriding it?**

Yes. Use `super.methodName()`.

### **Does JavaScript support multiple inheritance?**

Not through multiple parent classes. A class can extend only one class, but it can combine behavior through composition and other patterns.

### **What is multilevel inheritance?**

Inheritance through a chain of classes. For example, `SeniorDeveloper` extends `Developer`, which extends `Employee`.

### **What is hierarchical inheritance?**

Multiple child classes inherit from one parent class.

### **What is the difference between overriding and overloading?**

Overriding replaces inherited method behavior in a child class.

Overloading provides multiple signatures for a method name. TypeScript supports overload signatures, while JavaScript does not support traditional signature-based overloading.

### **What happens if a child class does not define a constructor?**

JavaScript provides a default derived constructor that forwards its arguments to the parent constructor.

Conceptually:

```
constructor(...args) {
    super(...args);
}
```

### **Can a child class access a private parent property?**

No. A private member is accessible only inside the class where it is declared. A protected member is accessible inside subclasses in TypeScript.

# **OOP Lesson 5: Polymorphism**

## **What is polymorphism?**

Polymorphism is one of the four fundamental principles of OOP.

The word polymorphism means "many forms."

In programming, polymorphism allows the same operation or method call to produce different behavior depending on the object involved.

Consider an Employee Management System.

Different employees perform different activities:

- A Developer writes code.
- A Manager manages a team.
- A Tester tests software.

Suppose all employees have a method called `performWork()`.

The method name is the same, but its behavior differs for each employee.

That's polymorphism.

## **A simple example**

```
class Employee {
    performWork() {
        console.log("Employee is working");
    }
}

class Developer extends Employee {
    performWork() {
        console.log("Developer is writing code");
    }
}

class Manager extends Employee {
    performWork() {
        console.log("Manager is managing the team");
    }
}

class Tester extends Employee {
    performWork() {
        console.log("Tester is testing the application");
    }
}

const developer = new Developer();
const manager = new Manager();
const tester = new Tester();

developer.performWork();
manager.performWork();
tester.performWork();
```

Output:

```
Developer is writing code
Manager is managing the team
Tester is testing the application
```

Notice:

- All three classes have the same method name.
- Each class provides a different implementation.
- The same method call produces different behavior.

This is polymorphism through method overriding.

## **Runtime polymorphism**

Runtime polymorphism occurs when the method implementation is selected at runtime based on the actual object.

Let's understand this with an example.

```
class Employee {
    performWork() {
        console.log("Employee is working");
    }
}

class Developer extends Employee {
    performWork() {
        console.log("Writing code");
    }
}

class Manager extends Employee {
    performWork() {
        console.log("Managing team");
    }
}

function startWork(employee) {
    employee.performWork();
}

const developer = new Developer();
const manager = new Manager();

startWork(developer);
startWork(manager);
```

Output:

```
Writing code
Managing team
```

Look at this function:

```
function startWork(employee) {
    employee.performWork();
}
```

It does not know whether `employee` is a Developer or Manager.

It simply calls `performWork()`.

At runtime, JavaScript uses the actual object's method implementation.

This behavior is often called dynamic dispatch.

### **What is dynamic dispatch?**

Dynamic dispatch is the process of selecting which overridden method to execute based on the actual object at runtime.

For example:

```
startWork(developer);
```

Calls `Developer.performWork()`.

```
startWork(manager);
```

Calls `Manager.performWork()`.

The method selection happens at runtime.

## **Polymorphism using TypeScript interfaces**

TypeScript interfaces make this pattern easier to express and type-check.

Let's define a common contract.

```
interface Employee {
    performWork(): void;
}
```

Now create multiple implementations.

```
class Developer implements Employee {
    performWork(): void {
        console.log("Developer is writing code");
    }
}

class Manager implements Employee {
    performWork(): void {
        console.log("Manager is managing the team");
    }
}

class Tester implements Employee {
    performWork(): void {
        console.log("Tester is testing the application");
    }
}
```

Now create a function:

```
function startWork(employee: Employee): void {
    employee.performWork();
}

startWork(new Developer());
startWork(new Manager());
startWork(new Tester());
```

Output:

```
Developer is writing code
Manager is managing the team
Tester is testing the application
```

The function accepts any object that satisfies the `Employee` interface.

It does not depend on a particular class.

This is polymorphism through a shared interface.

## **Duck typing in JavaScript**

JavaScript also supports polymorphic behavior through duck typing.

Duck typing means an object is considered suitable based on the methods and properties it provides, rather than its class name or inheritance relationship.

The idea is:

"If an object provides the behavior you need, you can use it."

Consider:

```
class Developer {
    performWork() {
        console.log("Writing code");
    }
}

class Robot {
    performWork() {
        console.log("Performing automated tasks");
    }
}

function startWork(worker) {
    worker.performWork();
}

startWork(new Developer());
startWork(new Robot());
```

Output:

```
Writing code
Performing automated tasks
```

Notice:

- `Developer` does not inherit from `Robot`.
- `Robot` does not inherit from `Developer`.
- Both provide a `performWork()` method.
- The function works with both objects.

JavaScript does not require an explicit interface declaration for this.

### **Duck typing in TypeScript**

TypeScript also supports structural typing.

This means compatibility is generally based on an object's structure, not its declared class name.

Example:

```
interface Worker {
    performWork(): void;
}

class Developer {
    performWork(): void {
        console.log("Writing code");
    }
}

class Robot {
    performWork(): void {
        console.log("Performing automated tasks");
    }
}

function startWork(worker: Worker): void {
    worker.performWork();
}

startWork(new Developer());
startWork(new Robot());
```

Both classes satisfy the `Worker` structure.

Neither class needs to explicitly write:

```
implements Worker
```

The compiler checks whether the required structure exists.

## **Types of polymorphism**

For interviews, understand these common categories.

### **Runtime polymorphism**

Also called dynamic polymorphism.

It commonly occurs through method overriding and dynamic dispatch.

Example:

```
class Animal {
    makeSound() {
        console.log("Animal sound");
    }
}

class Dog extends Animal {
    makeSound() {
        console.log("Bark");
    }
}

class Cat extends Animal {
    makeSound() {
        console.log("Meow");
    }
}

const animals = [new Dog(), new Cat()];

animals.forEach(animal => animal.makeSound());
```

Output:

```
Bark
Meow
```

### **Compile-time polymorphism**

Compile-time polymorphism is commonly associated with method overloading and operator overloading in languages such as Java and C++.

The compiler determines which implementation or operation applies based on the supplied types and arguments.

TypeScript supports method overload signatures.

```
class Calculator {
    add(a: number, b: number): number;
    add(a: string, b: string): string;

    add(
        a: number | string,
        b: number | string
    ): number | string {
        if (typeof a === "number" && typeof b === "number") {
            return a + b;
        }

        if (typeof a === "string" && typeof b === "string") {
            return a + b;
        }

        throw new Error("Invalid arguments");
    }
}

const calculator = new Calculator();

console.log(calculator.add(10, 20));
console.log(calculator.add("Good ", "Morning"));
```

Output:

```
30
Good Morning
```

Important distinction:

TypeScript checks overload signatures during compilation. JavaScript executes one implementation at runtime. JavaScript does not have traditional method overloading based on parameter signatures.

## **Polymorphism vs inheritance**

These concepts are related but different.

| Inheritance                                           | Polymorphism                                                          |
| ----------------------------------------------------- | --------------------------------------------------------------------- |
| Allows a class to acquire behavior from another class | Allows the same operation to have different behavior                  |
| Uses `extends`                                        | Often uses overriding or shared interfaces                            |
| Focuses on class relationships and code reuse         | Focuses on interchangeable behavior                                   |
| Example: Developer extends Employee                   | Example: Developer and Manager respond differently to `performWork()` |

Inheritance is one way to implement runtime polymorphism.

But polymorphism does not always require inheritance. Duck typing and shared interfaces also support polymorphic behavior.

## **Practical example: Notification system**

Let's build a realistic example.

An application sends notifications through different channels:

- Email
- SMS
- Push notification

Each channel has a different implementation, but the application uses one common operation: `send()`.

```
interface Notification {
    send(message: string): void;
}

class EmailNotification implements Notification {
    send(message: string): void {
        console.log("Email sent:", message);
    }
}

class SMSNotification implements Notification {
    send(message: string): void {
        console.log("SMS sent:", message);
    }
}

class PushNotification implements Notification {
    send(message: string): void {
        console.log("Push notification sent:", message);
    }
}

function notifyUser(
    notification: Notification,
    message: string
): void {
    notification.send(message);
}

notifyUser(
    new EmailNotification(),
    "Your order has been shipped"
);

notifyUser(
    new SMSNotification(),
    "Your payment was successful"
);

notifyUser(
    new PushNotification(),
    "You have a new message"
);
```

Output:

```
Email sent: Your order has been shipped
SMS sent: Your payment was successful
Push notification sent: You have a new message
```

Why is this useful?

Suppose you add WhatsApp notifications later.

You create another class implementing `Notification`.

You don't need to rewrite `notifyUser()`.

This makes the application easier to extend.

## **Common mistakes**

- Thinking polymorphism always requires inheritance.
- Confusing method overriding with method overloading.
- Assuming JavaScript supports traditional signature-based overloading.
- Thinking all objects must belong to the same class to be used by one function.
- Confusing a method name being identical with actual polymorphic behavior. The objects must provide compatible behavior for the operation being called.

## **Interview questions with answers**

### **What is polymorphism?**

Polymorphism allows the same operation or method call to behave differently depending on the object or implementation involved.

### **What are the two commonly discussed forms of polymorphism?**

- Compile-time polymorphism, commonly associated with overloading.
- Runtime polymorphism, commonly associated with overriding and dynamic dispatch.

### **What is method overriding?**

It occurs when a child class provides its own implementation of an inherited method.

### **What is dynamic dispatch?**

It is the runtime selection of the appropriate overridden method based on the actual object.

### **Does polymorphism require inheritance?**

No. It can also be achieved through interfaces, structural typing, and duck typing.

### **What is duck typing?**

An object is considered suitable based on the methods and properties it provides, rather than its class or inheritance relationship.

### **What is structural typing?**

A type system approach in which compatibility is based on the structure of an object.

TypeScript uses structural typing.

### **What is the difference between overloading and overriding?**

Overloading provides multiple signatures for a method name.

Overriding provides a new implementation of an inherited method in a child class.

### **Does JavaScript support method overloading?**

Not traditional signature-based overloading. A method can inspect its arguments and handle different cases, but defining multiple methods with the same name does not create separate overloads.

### **Why is polymorphism useful in real applications?**

It allows different implementations to be used through a common contract. This reduces dependencies on specific classes and makes it easier to add new implementations.

# **OOP Lesson 6: Composition vs Inheritance**

Both composition and inheritance help you reuse code and organize application behavior.

The difference is how classes and objects relate to each other.

## **Inheritance: "Is-a" relationship**

Inheritance represents an "is-a" relationship.

Examples:

- A Developer is an Employee.
- A Manager is an Employee.
- A Dog is an Animal.

A child class inherits properties and methods from its parent class.

Example:

```
class Employee {
    constructor(name) {
        this.name = name;
    }

    work() {
        console.log(this.name, "is working");
    }
}

class Developer extends Employee {
    writeCode() {
        console.log(this.name, "is writing code");
    }
}

const developer = new Developer("Rahul");

developer.work();
developer.writeCode();
```

Output:

```
Rahul is working
Rahul is writing code
```

`Developer` inherits the `work()` method from `Employee`.

## **Composition: "Has-a" relationship**

Composition represents a "has-a" relationship.

Examples:

- An Employee has a Logger.
- A Car has an Engine.
- A Computer has a Processor.
- An Order has OrderItems.

Instead of inheriting functionality from another class, an object contains or uses another object.

Let's understand with an example.

### **Without composition**

Suppose an employee needs logging functionality.

You might put the logging method directly inside the Employee class.

```
class Employee {
    constructor(name) {
        this.name = name;
    }

    work() {
        console.log(this.name, "is working");
    }

    log(message) {
        console.log("LOG:", message);
    }
}

const employee = new Employee("Rahul");

employee.work();
employee.log("Work started");
```

This works, but logging functionality is now mixed into the Employee class.

What if other parts of the application also need logging?

You might end up duplicating the same logging logic in several classes.

Composition provides a better structure.

### **With composition**

Create a separate Logger class.

```
class Logger {
    log(message) {
        console.log("LOG:", message);
    }
}
```

Now create an Employee class that uses Logger.

```
class Employee {
    constructor(name, logger) {
        this.name = name;
        this.logger = logger;
    }

    work() {
        this.logger.log(`${this.name} started working`);
    }
}

const logger = new Logger();

const employee = new Employee("Rahul", logger);

employee.work();
```

Output:

```
LOG: Rahul started working
```

Understand this line:

```
this.logger = logger;
```

The Employee object stores a reference to the Logger object.

Then:

```
this.logger.log(...)
```

calls the Logger's method.

The Employee does not need to know how logging works internally.

It only needs an object that provides the required `log()` operation.

This is composition.

## **Visual comparison**

**Inheritance: Is-a**

**Employee**

Parent class

**Developer**

Inherits from Employee

**Composition: Has-a**

**Employee**

Uses another object

**Logger**

Provides logging

Inheritance establishes a class hierarchy. Composition connects independent objects.

## **Why is composition often preferred?**

Consider an application with these requirements:

- Employees need logging.
- Managers need logging.
- Reports need logging.
- Payment services need logging.

With inheritance, you might create complicated class hierarchies to reuse logging.

With composition, each object receives a Logger.

This offers several advantages.

### **Reusability**

One Logger class works with multiple objects.

### **Flexibility**

You can replace one Logger implementation with another.

### **Less dependency on class hierarchies**

Classes do not need to inherit from a common parent simply to share functionality.

### **Easier testing**

You can provide a fake Logger during testing and check whether the application calls it correctly.

## **Composition with different implementations**

Suppose your application supports two logging mechanisms:

- Console logging.
- File logging.

First, define a common contract in TypeScript.

```
interface Logger {
    log(message: string): void;
}
```

Create the implementations:

```
class ConsoleLogger implements Logger {
    log(message: string): void {
        console.log("CONSOLE:", message);
    }
}

class FileLogger implements Logger {
    log(message: string): void {
        console.log("FILE:", message);
    }
}
```

Now create Employee:

```
class Employee {
    constructor(
        public name: string,
        private logger: Logger
    ) {}

    work(): void {
        this.logger.log(`${this.name} started working`);
    }
}
```

Use either implementation:

```
const consoleLogger = new ConsoleLogger();
const fileLogger = new FileLogger();

const employee1 = new Employee("Rahul", consoleLogger);
const employee2 = new Employee("Priya", fileLogger);

employee1.work();
employee2.work();
```

Output:

```
CONSOLE: Rahul started working
FILE: Priya started working
```

The Employee class doesn't depend on `ConsoleLogger` or `FileLogger` directly.

It depends on the `Logger` contract.

This is a powerful design technique.

## **Composition vs inheritance in a real example**

Consider a vehicle application.

You have these requirements:

- A Car has an Engine.
- A Bike has an Engine.
- A Car has a GPS system.
- A Bike might not have GPS.
- Both vehicles can start.

You could use inheritance to represent a shared vehicle type, and composition to provide engine and GPS functionality.

```
interface Engine {
    start(): void;
}

class PetrolEngine implements Engine {
    start(): void {
        console.log("Petrol engine started");
    }
}

class ElectricEngine implements Engine {
    start(): void {
        console.log("Electric engine started");
    }
}

class GPS {
    navigate(): void {
        console.log("Navigation started");
    }
}

class Vehicle {
    constructor(protected engine: Engine) {}

    startVehicle(): void {
        this.engine.start();
    }
}

class Car extends Vehicle {
    constructor(
        engine: Engine,
        private gps: GPS
    ) {
        super(engine);
    }

    navigate(): void {
        this.gps.navigate();
    }
}

const car = new Car(new ElectricEngine(), new GPS());

car.startVehicle();
car.navigate();
```

Output:

```
Electric engine started
Navigation started
```

Here:

- `Car` extends `Vehicle`, representing an is-a relationship.
- `Car` contains an Engine and GPS, representing has-a relationships.
- The Engine implementation is replaceable.

You don't need a separate subclass for every combination of engine and vehicle features.

## **What is dependency injection?**

The previous examples introduced another important concept: dependency injection.

A dependency is an object or service another object needs to perform its work.

For example, Employee depends on Logger.

Dependency injection means supplying that dependency from outside instead of creating it internally.

Compare these two approaches.

### **Without dependency injection**

```
class Employee {
    private logger = new ConsoleLogger();

    work(): void {
        this.logger.log("Employee is working");
    }
}
```

Problem:

- Employee creates its own logger.
- Replacing the logger requires changing Employee.
- Testing becomes harder because the logger is fixed.

### **With dependency injection**

```
class Employee {
    constructor(private logger: Logger) {}

    work(): void {
        this.logger.log("Employee is working");
    }
}

const employee = new Employee(new ConsoleLogger());
```

Now the dependency is supplied from outside.

You can replace it without modifying Employee.

We'll study dependency injection in more detail later.

## **Types of dependency injection**

Three commonly discussed forms are:

| Type                  | Explanation                                       |
| --------------------- | ------------------------------------------------- |
| Constructor injection | Dependency is supplied through the constructor    |
| Setter injection      | Dependency is supplied through a setter           |
| Method injection      | Dependency is supplied through a method parameter |

Examples:

Constructor injection:

```
class Employee {
    constructor(private logger: Logger) {}
}
```

Setter injection:

```
class Employee {
    private logger!: Logger;

    setLogger(logger: Logger): void {
        this.logger = logger;
    }
}
```

Method injection:

```
class Employee {
    work(logger: Logger): void {
        logger.log("Working");
    }
}
```

Constructor injection is common when a dependency is required for the object to function correctly.

## **When should you use inheritance?**

Use inheritance when:

- There is a genuine is-a relationship.
- The child can safely behave like its parent.
- The parent provides meaningful shared behavior.
- You want to specialize a general class.

Example: `Developer extends Employee`.

## **When should you use composition?**

Use composition when:

- An object needs another object's functionality.
- You want to combine independent behaviors.
- You need to replace implementations easily.
- You want to avoid deep inheritance hierarchies.

Example: `Employee has a Logger`.

## **Interview questions with answers**

### **What is composition?**

Composition is an OOP technique where an object contains or uses other objects to provide functionality.

### **What is the difference between inheritance and composition?**

Inheritance represents an is-a relationship. Composition represents a has-a relationship.

### **Why is composition often preferred over inheritance?**

Composition offers greater flexibility, reduces dependency on class hierarchies, and makes behavior easier to replace and test.

### **Does composition mean code reuse?**

Yes. Objects reuse the functionality of other objects by collaborating with them.

### **What is dependency injection?**

Dependency injection is a technique where an object receives its dependencies from outside instead of creating them internally.

### **What is constructor injection?**

It is dependency injection through a class constructor.

### **Can inheritance and composition be used together?**

Yes. A class can inherit from a parent and also contain other objects.

### **Is composition always better than inheritance?**

No. Use inheritance for genuine is-a relationships. Use composition for has-a relationships and interchangeable functionality.

### **What is tight coupling?**

Tight coupling occurs when one component depends heavily on the internal details or specific implementation of another component.

### **How does composition reduce coupling?**

It allows objects to depend on contracts or interfaces rather than concrete implementations.

# **OOP Lesson 7: Interfaces vs Abstract Classes in Depth**

We introduced interfaces and abstract classes in earlier lessons. Now we'll examine their behavior, differences, and practical use in TypeScript.

## **What is an interface?**

An interface defines a contract that describes the structure an object must follow.

It specifies:

- Which properties an object must have.
- Which methods it must provide.
- The expected types of those properties and methods.

It does not provide the implementation of those methods.

Example:

```
interface Employee {
    id: number;
    name: string;
    department: string;

    displayDetails(): void;
}
```

This interface defines the required structure of an Employee.

Any object assigned to this type must have:

- A numeric `id`.
- A string `name`.
- A string `department`.
- A `displayDetails()` method that returns `void`.

## **Implementing an interface in a class**

A class uses the `implements` keyword to follow an interface contract.

```
interface Employee {
    id: number;
    name: string;

    displayDetails(): void;
}

class Developer implements Employee {
    constructor(
        public id: number,
        public name: string
    ) {}

    displayDetails(): void {
        console.log(this.id, this.name);
    }
}

const developer = new Developer(101, "Rahul");

developer.displayDetails();
```

Output:

```
101 Rahul
```

The class must provide all required members of the interface.

This is invalid:

```
class Developer implements Employee {
    id = 101;
}
```

Why?

Because it does not provide the required `name` property and `displayDetails()` method.

TypeScript checks whether the class satisfies the contract.

## **An interface can describe an object without a class**

This is an important TypeScript feature.

You don't always need a class to use an interface.

```
interface Employee {
    id: number;
    name: string;
}

const employee: Employee = {
    id: 101,
    name: "Rahul"
};

console.log(employee.name);
```

Output:

```
Rahul
```

The object literal satisfies the interface structure.

This demonstrates TypeScript's structural type system.

## **What is structural typing?**

Structural typing means TypeScript checks whether an object has the required properties and methods.

It generally does not require the object to explicitly declare its class or interface relationship.

Example:

```
interface Worker {
    name: string;
    work(): void;
}

class Developer {
    name = "Rahul";

    work(): void {
        console.log("Writing code");
    }
}

function startWork(worker: Worker): void {
    console.log(worker.name);
    worker.work();
}

const developer = new Developer();

startWork(developer);
```

Output:

```
Rahul
Writing code
```

Notice:

```
class Developer
```

does not explicitly say:

```
implements Worker
```

It still satisfies the `Worker` interface because it has the required structure.

This is structural typing.

### **Structural typing vs nominal typing**

| Structural typing                      | Nominal typing                                                   |
| -------------------------------------- | ---------------------------------------------------------------- |
| Compatibility depends on structure     | Compatibility depends on declared type identity or relationships |
| Checks required properties and methods | Checks declared type relationships                               |
| Used by TypeScript                     | Commonly associated with Java and C#                             |

TypeScript is primarily structurally typed.

## **Optional and readonly properties in interfaces**

Interfaces support optional properties and readonly properties.

### **Optional properties**

Use `?` when a property is not required.

```
interface Employee {
    id: number;
    name: string;
    email?: string;
}

const employee1: Employee = {
    id: 101,
    name: "Rahul"
};

const employee2: Employee = {
    id: 102,
    name: "Priya",
    email: "priya@example.com"
};
```

Both objects are valid.

The email property is optional.

### **Readonly properties**

Use `readonly` when a property should not be reassigned through that type.

```
interface Employee {
    readonly id: number;
    name: string;
}

const employee: Employee = {
    id: 101,
    name: "Rahul"
};

employee.name = "Amit";

// TypeScript error
employee.id = 102;
```

The `id` property is readonly.

Remember: `readonly` is a compile-time restriction. It does not freeze the object at runtime.

## **Extending interfaces**

An interface can extend another interface.

This allows you to build more specific contracts from existing ones.

```
interface Person {
    name: string;
    age: number;
}

interface Employee extends Person {
    employeeId: number;
    department: string;
}
```

Now `Employee` includes all the properties from `Person`, plus its own properties.

A valid object:

```
const employee: Employee = {
    name: "Rahul",
    age: 28,
    employeeId: 101,
    department: "Engineering"
};
```

### **Multiple interface inheritance**

An interface can extend multiple interfaces.

```
interface Person {
    name: string;
}

interface Worker {
    work(): void;
}

interface Employee extends Person, Worker {
    employeeId: number;
}
```

An object implementing `Employee` must satisfy all three contracts.

This is one way TypeScript supports combining multiple interface contracts.

## **Interfaces can describe function types**

Interfaces are not limited to objects with properties and methods.

They can also describe functions.

```
interface Calculator {
    (a: number, b: number): number;
}

const add: Calculator = (a, b) => {
    return a + b;
};

console.log(add(10, 20));
```

Output:

```
30
```

The interface describes a function that:

- Accepts two numbers.
- Returns a number.

## **Interfaces can describe arrays and index signatures**

An interface can describe objects that use dynamic keys.

Example:

```
interface EmployeeDirectory {
    [employeeId: number]: string;
}

const employees: EmployeeDirectory = {
    101: "Rahul",
    102: "Priya",
    103: "Amit"
};

console.log(employees[102]);
```

Output:

```
Priya
```

The index signature means numeric keys map to string values.

## **What is an abstract class?**

An abstract class is a class designed to serve as a base for other classes.

It can define:

- Properties.
- Constructors.
- Implemented methods.
- Abstract methods.

Unlike an interface, an abstract class can provide reusable implementation and maintain instance state.

Example:

```
abstract class Employee {
    constructor(
        public name: string,
        protected salary: number
    ) {}

    displayName(): void {
        console.log("Employee:", this.name);
    }

    abstract calculateBonus(): number;
}
```

This class provides:

- A constructor.
- Employee properties.
- An implemented `displayName()` method.
- An abstract `calculateBonus()` method.

The abstract method has no implementation.

### **Extending an abstract class**

```
abstract class Employee {
    constructor(
        public name: string,
        protected salary: number
    ) {}

    displayName(): void {
        console.log("Employee:", this.name);
    }

    abstract calculateBonus(): number;
}

class Developer extends Employee {
    calculateBonus(): number {
        return this.salary * 0.10;
    }
}

class Manager extends Employee {
    calculateBonus(): number {
        return this.salary * 0.20;
    }
}

const developer = new Developer("Rahul", 60000);
const manager = new Manager("Priya", 80000);

developer.displayName();
console.log(developer.calculateBonus());

manager.displayName();
console.log(manager.calculateBonus());
```

Output:

```
Employee: Rahul
6000
Employee: Priya
16000
```

Both child classes reuse the parent's constructor and `displayName()` method.

Each child provides its own bonus calculation.

## **Can an abstract class implement an interface?**

Yes.

An abstract class can implement an interface and provide some or all of its functionality.

Example:

```
interface Employee {
    name: string;
    work(): void;
}

abstract class BaseEmployee implements Employee {
    constructor(public name: string) {}

    displayName(): void {
        console.log(this.name);
    }

    abstract work(): void;
}

class Developer extends BaseEmployee {
    work(): void {
        console.log("Writing code");
    }
}
```

Here:

- `Employee` defines the contract.
- `BaseEmployee` provides shared implementation.
- `Developer` completes the required behavior.

This is useful when multiple classes need a common foundation.

## **Interface vs abstract class: Complete comparison**

| Feature                               | Interface        | Abstract class |
| ------------------------------------- | ---------------- | -------------- |
| Defines a contract                    | Yes              | Yes            |
| Can declare properties                | Yes              | Yes            |
| Can declare methods                   | Yes              | Yes            |
| Provides implemented instance methods | No               | Yes            |
| Has constructor                       | No               | Yes            |
| Can maintain instance state           | No runtime state | Yes            |
| Supports access modifiers for members | No               | Yes            |
| Can extend multiple interfaces        | Yes              | Not applicable |
| Can extend multiple classes           | Not applicable   | No             |
| A class can implement multiple        | Yes              | Not applicable |
| Direct instantiation                  | Not possible     | Not possible   |
| Exists at runtime                     | No               | Yes            |

## **Important: Interfaces disappear after compilation**

Consider:

```
interface Payment {
    pay(amount: number): void;
}
```

TypeScript uses this interface during type checking.

After compilation, the interface is removed.

For example:

```
class UpiPayment {
    pay(amount) {
        console.log("UPI payment:", amount);
    }
}
```

The JavaScript output contains the class, but not the interface.

An abstract class behaves differently.

```
abstract class Payment {
    displayMessage() {
        console.log("Payment started");
    }
}
```

The abstract class becomes a JavaScript class. You cannot instantiate it directly in TypeScript, but its runtime class definition remains.

## **Declaration merging in TypeScript**

An interesting interview topic is declaration merging.

TypeScript allows multiple declarations of an interface with the same name to merge.

Example:

```
interface Employee {
    id: number;
}

interface Employee {
    name: string;
}

const employee: Employee = {
    id: 101,
    name: "Rahul"
};
```

The resulting interface contains both properties.

This feature is useful when extending existing type declarations, including declarations from libraries.

Classes do not support the same interface-style declaration merging.

## **When should you use each?**

### **Use an interface when:**

- You only need to define a contract.
- Different classes or object literals must follow the same structure.
- You want a class to implement multiple contracts.
- You don't need shared instance implementation.

Examples:

- `Payment`
- `Logger`
- `Notification`
- `EmployeeResponse`

### **Use an abstract class when:**

- Related classes share common state.
- You want to provide reusable methods.
- You need a common constructor.
- Subclasses must implement certain operations.

Examples:

- `BaseEmployee`
- `BasePaymentProcessor`
- `BaseNotificationService`

### **Real-world design example**

Suppose an application has multiple notification services.

An interface might be sufficient:

```
interface NotificationService {
    send(message: string): void;
}
```

If every notification service needs shared retry logic, logging, and configuration, an abstract class might be more suitable.

The decision depends on whether you need only a contract or a reusable base implementation.

## **Interview questions with answers**

### **What is an interface in TypeScript?**

An interface defines the expected structure of an object, including its properties and methods.

### **Does an interface provide method implementation?**

No. It describes the method signature. The implementation is supplied by a class or object.

### **What is structural typing?**

It is a type-checking approach where compatibility depends on the structure of an object rather than its declared identity.

### **Can an object satisfy an interface without using&#x20;**`implements`**?**

Yes. If the object has the required structure, TypeScript considers it compatible.

### **Can an interface extend multiple interfaces?**

Yes.

```
interface Employee extends Person, Worker {}
```

### **Can a class implement multiple interfaces?**

Yes.

```
class Developer implements Employee, Worker {}
```

### **Can an interface contain optional properties?**

Yes. Use `?`.

```
interface Employee {
    email?: string;
}
```

### **What is an abstract class?**

An abstract class is a base class that cannot be instantiated directly and can contain both implemented and abstract methods.

### **Can an abstract class have a constructor?**

Yes. The constructor initializes the inherited portion of a concrete subclass.

### **Can an abstract class implement an interface?**

Yes.

### **What is declaration merging?**

It is a TypeScript feature that combines multiple declarations with the same interface name into one interface.

### **What is the biggest difference between an interface and an abstract class?**

An interface defines a contract without runtime implementation. An abstract class can provide shared runtime behavior and instance state.

### **Which should you prefer, interface or abstract class?**

Use an interface when you need a contract. Use an abstract class when related classes need shared implementation or state.

# **OOP Lesson 8: SOLID Principles**

SOLID is a set of five object-oriented design principles.

These principles help you write software that is:

- Easier to maintain.
- Easier to test.
- Easier to extend.
- Less dependent on specific implementations.
- Less likely to break when requirements change.

SOLID is especially important in large applications where multiple developers work on the same codebase.

Let's study each principle using TypeScript examples.

## **Single Responsibility Principle (SRP)**

A class should have one responsibility and one primary reason to change.

This does not mean a class must contain only one method.

It means its methods should belong to one cohesive responsibility.

### **Example: Violating SRP**

Suppose you have an employee management application.

```
class Employee {
    constructor(
        public name: string,
        public salary: number
    ) {}

    calculateSalary(): number {
        return this.salary;
    }

    saveToDatabase(): void {
        console.log("Saving employee to database");
    }

    generateReport(): void {
        console.log("Generating employee report");
    }
}
```

What responsibilities does this class handle?

- Employee data and salary calculation.
- Database operations.
- Report generation.

These responsibilities have different reasons to change.

For example:

- A salary calculation requirement changes.
- The database technology changes.
- The report format changes.

All three changes affect the same class.

This makes the class difficult to maintain.

### **Refactoring using SRP**

Separate the responsibilities.

```
class Employee {
    constructor(
        public name: string,
        public salary: number
    ) {}

    calculateSalary(): number {
        return this.salary;
    }
}

class EmployeeRepository {
    save(employee: Employee): void {
        console.log("Saving employee:", employee.name);
    }
}

class EmployeeReport {
    generate(employee: Employee): void {
        console.log("Generating report for:", employee.name);
    }
}
```

Now each class has a focused responsibility.

| Class              | Responsibility                    |
| ------------------ | --------------------------------- |
| Employee           | Employee data and salary behavior |
| EmployeeRepository | Saving employee data              |
| EmployeeReport     | Generating employee reports       |

If the database changes, you modify `EmployeeRepository`.

If the report format changes, you modify `EmployeeReport`.

The `Employee` class remains unaffected.

### **Real-world frontend example**

Consider a Vue component that:

- Displays employee information.
- Fetches employees from an API.
- Validates forms.
- Calculates salaries.
- Exports reports.

This component has too many responsibilities.

A better design separates these concerns:

- Vue component: display and user interaction.
- API service: backend communication.
- Validation module: form validation.
- Utility function: salary calculations.
- Report service: report generation.

### **Interview question**

**Does SRP mean one class should have only one method?**

Answer: No.

A class can have multiple methods. They should all support the same responsibility.

For example, an `EmployeeRepository` can have `save()`, `findById()`, `update()`, and `delete()` methods. All belong to employee data access.

## **Open/Closed Principle (OCP)**

Software entities should be:

- Open for extension.
- Closed for modification.

In simple terms, you should be able to add new functionality without repeatedly changing existing, stable code.

### **Example: Violating OCP**

Suppose your application supports two payment methods.

```
class PaymentProcessor {
    processPayment(
        type: string,
        amount: number
    ): void {
        if (type === "UPI") {
            console.log("Processing UPI:", amount);
        } else if (type === "CARD") {
            console.log("Processing card:", amount);
        }
    }
}
```

Now the business wants to support net banking.

You must modify `PaymentProcessor`.

```
else if (type === "NET_BANKING") {
    console.log("Processing net banking:", amount);
}
```

Later, the business adds wallets and gift cards.

You keep modifying the same class.

This design becomes harder to maintain.

### **Refactoring using OCP**

Use an interface and separate implementations.

```
interface PaymentMethod {
    pay(amount: number): void;
}

class UpiPayment implements PaymentMethod {
    pay(amount: number): void {
        console.log("UPI payment:", amount);
    }
}

class CardPayment implements PaymentMethod {
    pay(amount: number): void {
        console.log("Card payment:", amount);
    }
}

class NetBankingPayment implements PaymentMethod {
    pay(amount: number): void {
        console.log("Net banking payment:", amount);
    }
}

class PaymentProcessor {
    constructor(
        private paymentMethod: PaymentMethod
    ) {}

    process(amount: number): void {
        this.paymentMethod.pay(amount);
    }
}
```

Usage:

```
const payment = new PaymentProcessor(
    new UpiPayment()
);

payment.process(500);
```

Output:

```
UPI payment: 500
```

Now suppose you need to add wallet payment.

```
class WalletPayment implements PaymentMethod {
    pay(amount: number): void {
        console.log("Wallet payment:", amount);
    }
}
```

You don't need to modify `PaymentProcessor`.

You extend the application by adding another implementation.

### **What is the main idea?**

Instead of writing code that checks every possible payment type, define a common contract.

Each payment class handles its own behavior.

This example also uses polymorphism and composition.

### **Interview question**

**Does OCP mean you should never modify existing code?**

Answer: No.

Existing code sometimes needs modification because of bug fixes or changed requirements.

OCP encourages designs where adding new variations does not require repeatedly modifying stable, existing logic.

## **Liskov Substitution Principle (LSP)**

Objects of a child class should be usable wherever objects of the parent class are expected, without breaking the expected behavior.

This principle is about behavioral compatibility, not simply whether a child class has the correct methods.

### **Example: Violating LSP**

Consider a basic bird hierarchy.

```
class Bird {
    fly(): void {
        console.log("Bird is flying");
    }
}

class Sparrow extends Bird {}

class Penguin extends Bird {
    fly(): void {
        throw new Error("Penguins cannot fly");
    }
}
```

Now consider this function:

```
function makeBirdFly(bird: Bird): void {
    bird.fly();
}
```

Using a sparrow works:

```
makeBirdFly(new Sparrow());
```

Output:

```
Bird is flying
```

But using a penguin throws an error:

```
makeBirdFly(new Penguin());
```

Output:

```
Error: Penguins cannot fly
```

The problem is that `Penguin` violates the behavior expected from `Bird`.

A caller expects every `Bird` passed to `makeBirdFly()` to fly.

The child class breaks that expectation.

### **Refactoring using LSP**

Separate the general bird concept from flying behavior.

```
class Bird {
    eat(): void {
        console.log("Bird is eating");
    }
}

interface FlyingBird {
    fly(): void;
}

class Sparrow extends Bird implements FlyingBird {
    fly(): void {
        console.log("Sparrow is flying");
    }
}

class Penguin extends Bird {
    swim(): void {
        console.log("Penguin is swimming");
    }
}
```

Now the function accepts only birds that can fly.

```
function makeBirdFly(bird: FlyingBird): void {
    bird.fly();
}
```

Usage:

```
makeBirdFly(new Sparrow());
```

Output:

```
Sparrow is flying
```

You cannot accidentally pass a penguin because it does not satisfy `FlyingBird`.

### **Another important LSP example: Rectangle and Square**

A common design problem involves inheritance between rectangles and squares.

A mathematical square is a rectangle. But mutable rectangle behavior can make this inheritance problematic.

Consider:

```
class Rectangle {
    constructor(
        public width: number,
        public height: number
    ) {}

    setWidth(width: number): void {
        this.width = width;
    }

    setHeight(height: number): void {
        this.height = height;
    }

    getArea(): number {
        return this.width * this.height;
    }
}
```

Now create a square:

```
class Square extends Rectangle {
    constructor(size: number) {
        super(size, size);
    }

    setWidth(width: number): void {
        this.width = width;
        this.height = width;
    }

    setHeight(height: number): void {
        this.width = height;
        this.height = height;
    }
}
```

A caller expects to change only the rectangle's width.

```
function resizeRectangle(
    rectangle: Rectangle
): void {
    rectangle.setWidth(10);
    rectangle.setHeight(5);

    console.log(rectangle.getArea());
}
```

For a normal rectangle with initial dimensions 2 × 3:

```
50
```

For a square with initial size 2:

```
25
```

Why?

Because setting the square's height to 5 also changes its width to 5.

The square does not preserve the behavior expected by the rectangle operation.

This is a behavioral substitution problem.

A safer design is to avoid this inheritance relationship for mutable objects and use separate shapes with a shared abstraction for calculating area.

### **Interview question**

**Is it enough for a child class to implement all parent methods to satisfy LSP?**

Answer: No.

It must also preserve the expected behavior of those methods. A child class that throws unexpected errors, weakens guarantees, or changes expected behavior can violate LSP.

## **Interface Segregation Principle (ISP)**

A class should not be forced to implement methods it does not need.

In simple terms, prefer smaller, focused interfaces over one large interface.

### **Example: Violating ISP**

Suppose your application defines this interface:

```
interface Machine {
    print(): void;
    scan(): void;
    fax(): void;
}
```

A multifunction printer supports all three operations.

But a basic printer only prints.

```
class BasicPrinter implements Machine {
    print(): void {
        console.log("Printing document");
    }

    scan(): void {
        throw new Error("Scanning not supported");
    }

    fax(): void {
        throw new Error("Fax not supported");
    }
}
```

The basic printer is forced to implement methods it does not support.

This is a poor interface design.

### **Refactoring using ISP**

Split the interface into smaller contracts.

```
interface Printer {
    print(): void;
}

interface Scanner {
    scan(): void;
}

interface FaxMachine {
    fax(): void;
}
```

A basic printer only implements what it needs.

```
class BasicPrinter implements Printer {
    print(): void {
        console.log("Printing document");
    }
}
```

A multifunction printer implements all three.

```
class MultiFunctionPrinter
    implements Printer, Scanner, FaxMachine {

    print(): void {
        console.log("Printing document");
    }

    scan(): void {
        console.log("Scanning document");
    }

    fax(): void {
        console.log("Sending fax");
    }
}
```

Now each class implements only the capabilities it supports.

### **Real-world frontend example**

Suppose you define a large interface:

```
interface UserService {
    getUser(): void;
    updateUser(): void;
    deleteUser(): void;
    exportUserReport(): void;
    sendNotification(): void;
}
```

A component that only needs to display a user should not depend on every operation.

You could split these contracts into:

- `UserReader`
- `UserUpdater`
- `UserDeleter`
- `UserReportExporter`
- `NotificationSender`

This reduces unnecessary dependencies.

### **Interview question**

**What is the difference between ISP and SRP?**

Answer:

- SRP focuses on giving a class one cohesive responsibility.
- ISP focuses on keeping interfaces small so consumers do not depend on unnecessary methods.

SRP is about class responsibility. ISP is about interface design and dependency boundaries.

## **Dependency Inversion Principle (DIP)**

High-level modules should not depend directly on low-level modules.

Both should depend on abstractions.

This principle also says abstractions should not depend on details. Details should depend on abstractions.

Let's understand the problem first.

### **Example: Violating DIP**

Suppose an order service directly creates and uses an email service.

```
class EmailService {
    sendEmail(message: string): void {
        console.log("Sending email:", message);
    }
}

class OrderService {
    private emailService = new EmailService();

    placeOrder(): void {
        console.log("Order placed");

        this.emailService.sendEmail(
            "Your order has been placed"
        );
    }
}
```

The `OrderService` directly depends on `EmailService`.

What happens if the business wants SMS notifications instead?

You must modify `OrderService`.

What if you want both email and SMS?

The order service becomes increasingly dependent on concrete implementations.

This creates tight coupling.

### **Refactoring using DIP**

Introduce an abstraction.

```
interface NotificationService {
    send(message: string): void;
}
```

Implement it using email:

```
class EmailService implements NotificationService {
    send(message: string): void {
        console.log("Email:", message);
    }
}
```

Implement it using SMS:

```
class SmsService implements NotificationService {
    send(message: string): void {
        console.log("SMS:", message);
    }
}
```

Now update `OrderService`.

```
class OrderService {
    constructor(
        private notificationService: NotificationService
    ) {}

    placeOrder(): void {
        console.log("Order placed");

        this.notificationService.send(
            "Your order has been placed"
        );
    }
}
```

Usage:

```
const emailService = new EmailService();

const orderService = new OrderService(emailService);

orderService.placeOrder();
```

Output:

```
Order placed
Email: Your order has been placed
```

To use SMS, change only the supplied implementation:

```
const smsService = new SmsService();

const orderService = new OrderService(smsService);

orderService.placeOrder();
```

Output:

```
Order placed
SMS: Your order has been placed
```

The `OrderService` does not need to know whether the notification uses email or SMS.

It depends on the `NotificationService` abstraction.

### **Why is this called dependency inversion?**

In the original design:

```
OrderService
     |
     v
EmailService
```

The high-level business logic directly depends on the low-level technical implementation.

After refactoring:

```
       OrderService
             |
             v
    NotificationService
             ^
             |
       EmailService
       SmsService
```

Both high-level and low-level code depend on the abstraction.

The direction of dependency changes.

### **Is Dependency Injection the same as Dependency Inversion?**

No.

They are related, but different.

| Dependency Inversion                 | Dependency Injection               |
| ------------------------------------ | ---------------------------------- |
| A design principle                   | A technique                        |
| Encourages depending on abstractions | Supplies dependencies from outside |
| Reduces coupling                     | Helps implement loose coupling     |

In the example, this is dependency injection:

```
new OrderService(emailService);
```

The dependency is passed through the constructor.

This is called constructor injection.

Other injection methods include:

- Setter injection.
- Method injection.

### **Interview question**

**Does DIP require an interface in every situation?**

Answer: No.

The abstraction might be an interface, abstract class, or another suitable contract. The goal is to depend on a stable abstraction instead of a specific implementation.

## **All five SOLID principles together**

| Principle | Main idea                                                | Common problem it prevents      |
| --------- | -------------------------------------------------------- | ------------------------------- |
| SRP       | One cohesive responsibility per class                    | Classes doing unrelated work    |
| OCP       | Extend behavior without repeatedly modifying stable code | Growing conditional logic       |
| LSP       | Subtypes preserve expected behavior                      | Broken inheritance              |
| ISP       | Small, focused interfaces                                | Unnecessary method dependencies |
| DIP       | Depend on abstractions                                   | Tight coupling                  |

## **How SOLID principles work together**

Consider an order management application.

A well-structured design might have:

```
OrderController
      |
      v
OrderService
      |
      +------> PaymentMethod
      |             ^
      |             |
      |        UpiPayment
      |        CardPayment
      |
      +------> NotificationService
                    ^
                    |
               EmailService
               SmsService
```

Each principle contributes:

- SRP: Each class has a focused responsibility.
- OCP: New payment methods can be added.
- LSP: Payment implementations preserve the payment contract.
- ISP: Interfaces expose only necessary operations.
- DIP: OrderService depends on abstractions rather than concrete services.

SOLID does not mean creating as many interfaces and classes as possible. Use it to solve real design problems. Unnecessary abstraction also makes software harder to understand.

## **Interview practice with answers**

### **Question: A class handles API calls, validation, and UI formatting. Which principle does it violate?**

Answer: Single Responsibility Principle.

Explanation: These are separate responsibilities with different reasons to change. Separate the API, validation, and presentation logic.

### **Question: You add a new payment type by modifying a large switch statement. Which principle should you consider?**

Answer: Open/Closed Principle.

Explanation: Introduce a common payment contract and separate payment implementations.

### **Question: A subclass throws an exception for a method that its parent promises to support. Which principle is at risk?**

Answer: Liskov Substitution Principle.

Explanation: The subclass breaks the behavior expected from the parent type.

### **Question: A class implements ten methods but uses only two. Which principle is relevant?**

Answer: Interface Segregation Principle.

Explanation: Split the large interface into smaller contracts.

### **Question: A service creates its database connection directly using&#x20;**`new DatabaseConnection()`**. Which principle is at risk?**

Answer: Dependency Inversion Principle.

Explanation: The service depends on a concrete implementation. Pass a suitable database abstraction into the service instead.

### **Question: Which SOLID principle is closely related to dependency injection?**

Answer: Dependency Inversion Principle.

Explanation: DIP is the design principle. Dependency injection is a technique that helps implement it.

### **Question: Can a single design violate multiple SOLID principles?**

Answer: Yes.

Explanation: A large service that handles payments, database access, and notifications through hard-coded dependencies might violate SRP, OCP, and DIP simultaneously.

### **Question: Does SOLID apply only to object-oriented programming?**

Answer: SOLID was developed for object-oriented design, but its ideas also influence modular and functional software design.

## **Lesson 8 recap**

- SRP: Keep responsibilities cohesive.
- OCP: Extend without repeatedly modifying stable code.
- LSP: Preserve expected behavior when substituting subtypes.
- ISP: Keep interfaces focused.
- DIP: Depend on abstractions rather than concrete implementations.

# **OOP Lesson 9: Coupling, Cohesion, and Dependency Injection**

These three concepts help you understand how classes interact and how to design maintainable applications.

They are closely related to SOLID principles, especially the Single Responsibility and Dependency Inversion principles.

## **Coupling**

Coupling describes how much one class or module depends on another.

Consider two services:

- `OrderService` handles orders.
- `EmailService` sends emails.

If `OrderService` directly creates and controls a specific `EmailService`, the two classes are tightly coupled.

If `OrderService` depends on a general notification contract, they are loosely coupled.

### **Tight coupling**

Example:

```
class EmailService {
    send(message: string): void {
        console.log("Email:", message);
    }
}

class OrderService {
    private emailService = new EmailService();

    placeOrder(): void {
        console.log("Order placed");

        this.emailService.send("Order confirmed");
    }
}
```

Here:

```
private emailService = new EmailService();
```

The `OrderService` creates its own dependency.

Problems:

- Replacing email with SMS requires changing `OrderService`.
- Testing `OrderService` independently becomes harder.
- The service is tied to a specific implementation.

This is tight coupling.

### **Loose coupling**

Let's introduce an interface.

```
interface NotificationService {
    send(message: string): void;
}

class EmailService implements NotificationService {
    send(message: string): void {
        console.log("Email:", message);
    }
}

class SmsService implements NotificationService {
    send(message: string): void {
        console.log("SMS:", message);
    }
}

class OrderService {
    constructor(
        private notificationService: NotificationService
    ) {}

    placeOrder(): void {
        console.log("Order placed");

        this.notificationService.send("Order confirmed");
    }
}
```

Usage:

```
const email = new EmailService();
const order = new OrderService(email);

order.placeOrder();
```

Output:

```
Order placed
Email: Order confirmed
```

To use SMS:

```
const sms = new SmsService();
const order = new OrderService(sms);

order.placeOrder();
```

Output:

```
Order placed
SMS: Order confirmed
```

`OrderService` does not depend on a specific notification implementation.

It depends on the `NotificationService` contract.

This is loose coupling.

### **Tight vs loose coupling**

| Tight coupling                                | Loose coupling                     |
| --------------------------------------------- | ---------------------------------- |
| Strong dependency between modules             | Minimal dependency between modules |
| Concrete implementations are often hard-coded | Abstractions define interactions   |
| Changes can affect multiple modules           | Changes are more isolated          |
| Testing is harder                             | Testing is easier                  |
| Less flexible                                 | More flexible                      |

The goal is not to eliminate all dependencies. Classes need to collaborate.

The goal is to control dependencies and avoid unnecessary coupling.

## **Cohesion**

Cohesion describes how closely related the responsibilities inside a module or class are.

High cohesion means the members of a class work together toward one clear purpose.

Low cohesion means a class handles unrelated responsibilities.

### **Low cohesion**

```
class EmployeeManager {
    calculateSalary(): number {
        return 50000;
    }

    sendEmail(): void {
        console.log("Sending email");
    }

    generatePDF(): void {
        console.log("Generating PDF");
    }

    connectToDatabase(): void {
        console.log("Connecting to database");
    }
}
```

What is the responsibility of this class?

It is unclear.

It handles:

- Salary calculations.
- Email communication.
- PDF generation.
- Database connections.

These operations are unrelated.

This class has low cohesion.

### **High cohesion**

Separate the responsibilities.

```
class SalaryCalculator {
    calculateSalary(): number {
        return 50000;
    }
}

class EmailService {
    sendEmail(): void {
        console.log("Sending email");
    }
}

class PDFGenerator {
    generatePDF(): void {
        console.log("Generating PDF");
    }
}

class EmployeeRepository {
    connectToDatabase(): void {
        console.log("Connecting to database");
    }
}
```

Each class now has one clear purpose.

This is high cohesion.

### **High vs low cohesion**

| High cohesion            | Low cohesion               |
| ------------------------ | -------------------------- |
| Related responsibilities | Unrelated responsibilities |
| Clear purpose            | Unclear purpose            |
| Easier to maintain       | Harder to maintain         |
| Easier to test           | More difficult to test     |

## **Coupling and cohesion together**

These concepts are often discussed together.

A good software design generally aims for:

Preferred design

- Low coupling.
- High cohesion.

Think about them this way:

- Coupling examines relationships between modules.
- Cohesion examines relationships within a module.

Example:

```
Application
│
├── OrderService
│   └── Handles order operations
│
├── PaymentService
│   └── Handles payment operations
│
└── NotificationService
    └── Handles notifications
```

Each service has a focused purpose.

They communicate through well-defined contracts.

This supports high cohesion and low coupling.

## **Dependency Injection (DI)**

Dependency Injection is a technique in which an object receives the dependencies it needs from outside instead of creating them internally.

Let's understand the terminology.

Consider:

```
class OrderService {
    constructor(
        private notificationService: NotificationService
    ) {}
}
```

Here:

- `OrderService` is the dependent object.
- `NotificationService` is its dependency.
- The constructor receives that dependency.

The dependency is injected from outside.

### **Constructor injection**

This is the most common form of dependency injection.

```
interface Logger {
    log(message: string): void;
}

class ConsoleLogger implements Logger {
    log(message: string): void {
        console.log(message);
    }
}

class EmployeeService {
    constructor(private logger: Logger) {}

    createEmployee(): void {
        this.logger.log("Employee created");
    }
}

const logger = new ConsoleLogger();

const employeeService = new EmployeeService(logger);

employeeService.createEmployee();
```

Output:

```
Employee created
```

The `EmployeeService` receives its logger through the constructor.

Advantages:

- Dependencies are clear.
- Required dependencies are supplied when the object is created.
- Testing becomes easier.
- You can replace implementations without changing the service.

### **Setter injection**

In setter injection, the dependency is supplied after the object is created.

```
interface Logger {
    log(message: string): void;
}

class ConsoleLogger implements Logger {
    log(message: string): void {
        console.log(message);
    }
}

class EmployeeService {
    private logger!: Logger;

    setLogger(logger: Logger): void {
        this.logger = logger;
    }

    createEmployee(): void {
        this.logger.log("Employee created");
    }
}
```

Usage:

```
const service = new EmployeeService();

service.setLogger(new ConsoleLogger());

service.createEmployee();
```

The `!` is TypeScript's definite assignment assertion. It tells the compiler that the property will be assigned before use.

Important: If `createEmployee()` runs before `setLogger()`, the application will fail at runtime.

Setter injection is useful when a dependency is optional or replaceable after construction.

### **Method injection**

In method injection, you pass a dependency directly to a method.

```
interface Logger {
    log(message: string): void;
}

class ConsoleLogger implements Logger {
    log(message: string): void {
        console.log(message);
    }
}

class EmployeeService {
    createEmployee(logger: Logger): void {
        logger.log("Employee created");
    }
}
```

Usage:

```
const service = new EmployeeService();
const logger = new ConsoleLogger();

service.createEmployee(logger);
```

Here, the logger is needed only for that particular operation.

### **Comparison**

| Injection type | How dependency is supplied | Typical use                           |
| -------------- | -------------------------- | ------------------------------------- |
| Constructor    | During object creation     | Required dependencies                 |
| Setter         | After object creation      | Optional or replaceable dependencies  |
| Method         | During a method call       | Dependencies needed for one operation |

## **Dependency Injection vs Dependency Inversion**

These terms sound similar but mean different things.

| Dependency Inversion Principle       | Dependency Injection               |
| ------------------------------------ | ---------------------------------- |
| SOLID design principle               | Implementation technique           |
| Encourages depending on abstractions | Supplies dependencies from outside |
| Guides architecture                  | Helps construct objects            |

Example of DIP:

```
class EmployeeService {
    constructor(private logger: Logger) {}
}
```

`EmployeeService` depends on the `Logger` abstraction.

Example of DI:

```
const service = new EmployeeService(
    new ConsoleLogger()
);
```

The concrete logger is injected from outside.

## **What is a DI container?**

In a small application, you might create dependencies manually.

```
const logger = new ConsoleLogger();

const employeeService = new EmployeeService(logger);
```

But consider an application with hundreds of services.

Manually creating and connecting every dependency becomes difficult.

A Dependency Injection Container manages object creation and dependency relationships.

Conceptually:

```
DI Container
    |
    ├── Creates Logger
    |
    ├── Creates EmployeeRepository
    |
    └── Creates EmployeeService
             |
             ├── Logger
             └── EmployeeRepository
```

The container resolves the dependencies and supplies them to the objects.

Frameworks such as Angular provide built-in DI systems. Other frameworks and libraries offer different approaches.

You do not need a DI container for every application. Manual constructor injection is often sufficient for smaller systems.

## **Unit Testing and Mocking**

One major advantage of loose coupling and dependency injection is easier testing.

Let's understand why.

### **What is unit testing?**

Unit testing checks a small, isolated part of an application.

For example, you might test whether `EmployeeService` correctly creates an employee.

A unit test should focus on the behavior being tested, not on unrelated external systems.

### **What is mocking?**

A mock is a controlled replacement for a real dependency.

You use it to simulate behavior during a test.

Suppose `EmployeeService` depends on a logger.

```
interface Logger {
    log(message: string): void;
}

class EmployeeService {
    constructor(private logger: Logger) {}

    createEmployee(): string {
        this.logger.log("Employee created");

        return "Success";
    }
}
```

For testing, you don't need the real console logger.

You can create a mock.

```
class MockLogger implements Logger {
    messages: string[] = [];

    log(message: string): void {
        this.messages.push(message);
    }
}
```

Now test the service:

```
const mockLogger = new MockLogger();

const service = new EmployeeService(mockLogger);

const result = service.createEmployee();

console.log(result);
console.log(mockLogger.messages);
```

Output:

```
Success
["Employee created"]
```

What happened?

- We created a mock logger.
- We injected it into `EmployeeService`.
- We executed the method.
- We checked the returned value.
- We checked whether the expected log message was recorded.

We tested the employee service without depending on a real logging system.

### **Why is this useful?**

Imagine `EmployeeService` sends an email after creating an employee.

You don't want every unit test to send a real email.

Instead, inject a mock email service.

This makes tests:

- Faster.
- More predictable.
- Independent of external services.
- Easier to repeat.

### **Mock vs stub vs fake**

These terms are related, but they have different meanings.

| Test double | Purpose                                          |
| ----------- | ------------------------------------------------ |
| Dummy       | Passed into code but not meaningfully used       |
| Stub        | Returns predefined responses                     |
| Fake        | Provides a simplified working implementation     |
| Mock        | Records or verifies expected interactions        |
| Spy         | Observes calls to an existing function or object |

For example:

A stub notification service might always return success.

A mock notification service might record whether `send()` was called with the correct message.

In everyday development, people sometimes use these terms loosely. The distinctions are still useful for interviews.

## **Practical testing example**

Suppose an employee service calculates a bonus.

```
interface BonusPolicy {
    calculate(salary: number): number;
}

class TenPercentBonus implements BonusPolicy {
    calculate(salary: number): number {
        return salary * 0.10;
    }
}

class EmployeeService {
    constructor(private bonusPolicy: BonusPolicy) {}

    calculateEmployeeBonus(salary: number): number {
        return this.bonusPolicy.calculate(salary);
    }
}
```

Test it with a fake implementation:

```
class FixedBonus implements BonusPolicy {
    calculate(salary: number): number {
        return 5000;
    }
}

const service = new EmployeeService(new FixedBonus());

console.log(service.calculateEmployeeBonus(60000));
```

Output:

```
5000
```

The test does not depend on the real bonus calculation.

It supplies a controlled implementation.

In a real test framework such as Vitest or Jest, you would write assertions to verify the expected result.

## **How these concepts connect**

```
SOLID
  |
  ├── SRP
  |    └── Encourages high cohesion
  |
  ├── DIP
  |    └── Encourages loose coupling
  |
  └── OCP
       └── Supports extension through abstractions

Dependency Injection
  └── Supplies dependencies from outside

Unit Testing
  └── Uses injected mocks, stubs, and fakes
```

These concepts reinforce one another.

A class with one clear responsibility, few unnecessary dependencies, and injected collaborators is usually easier to test and maintain.

## **Interview questions with answers**

### **What is coupling?**

Coupling measures the degree of dependency between different modules or classes.

### **What is cohesion?**

Cohesion measures how closely related the responsibilities within a module or class are.

### **What is the ideal design?**

Generally, low coupling and high cohesion.

### **What is tight coupling?**

When one module depends strongly on a specific implementation of another module.

### **What is loose coupling?**

When modules communicate through well-defined abstractions and have fewer dependencies on implementation details.

### **What is dependency injection?**

A technique in which an object receives its dependencies from outside instead of creating them internally.

### **Which injection type is generally preferred for required dependencies?**

Constructor injection.

It makes required dependencies explicit and ensures they are supplied during object creation.

### **What is a DI container?**

A system that creates objects and resolves their dependencies automatically.

### **Why does dependency injection help unit testing?**

It allows real dependencies to be replaced with mocks, stubs, or fakes.

### **What is mocking?**

Replacing a real dependency with a controlled test object, often to verify interactions or simulate behavior.

### **What is the difference between a mock and a stub?**

A stub provides predefined responses. A mock also records or verifies expected interactions.

### **Does dependency injection always require a framework?**

No. Passing an object through a constructor is already dependency injection.

### **Does loose coupling mean classes should have no dependencies?**

No. Classes still need to collaborate. Loose coupling means reducing unnecessary dependence on specific implementations.

# **OOP Lesson 10: Design Patterns**

A design pattern is a reusable solution to a commonly occurring software design problem.

It is not a ready-made code snippet. It is a way to organize classes and objects to solve a particular problem.

For example:

Suppose your application supports UPI, card, and wallet payments.

You need a clean way to select the correct payment implementation without filling your code with conditional statements.

The Strategy pattern solves this kind of problem.

Design patterns help you:

- Reduce unnecessary code duplication.
- Improve flexibility.
- Separate responsibilities.
- Make code easier to maintain.
- Communicate design decisions with other developers.

## **The three categories of design patterns**

There are three main categories.

| Category   | What it focuses on                 | Main question                       |
| ---------- | ---------------------------------- | ----------------------------------- |
| Creational | Object creation                    | How should objects be created?      |
| Structural | Object and class relationships     | How should components be connected? |
| Behavioral | Communication and responsibilities | How should objects interact?        |

We'll study each category separately.

# **Creational Design Patterns**

Creational patterns deal with object creation.

The three patterns we'll cover are:

- Factory
- Singleton
- Builder

## **Factory Pattern**

### **The problem**

Suppose an application supports three notification types:

- Email
- SMS
- Push notification

A simple implementation might look like this:

```
interface Notification {
    send(message: string): void;
}

class EmailNotification implements Notification {
    send(message: string): void {
        console.log("Email:", message);
    }
}

class SmsNotification implements Notification {
    send(message: string): void {
        console.log("SMS:", message);
    }
}

class PushNotification implements Notification {
    send(message: string): void {
        console.log("Push:", message);
    }
}
```

Now imagine creating notification objects in several places.

```
const notificationType = "EMAIL";

let notification: Notification;

if (notificationType === "EMAIL") {
    notification = new EmailNotification();
} else if (notificationType === "SMS") {
    notification = new SmsNotification();
} else {
    notification = new PushNotification();
}
```

If multiple parts of the application repeat this creation logic, changing the creation process becomes difficult.

### **The solution: Factory**

A Factory centralizes object creation.

```
class NotificationFactory {
    static create(type: string): Notification {
        switch (type) {
            case "EMAIL":
                return new EmailNotification();

            case "SMS":
                return new SmsNotification();

            case "PUSH":
                return new PushNotification();

            default:
                throw new Error("Unsupported notification type");
        }
    }
}
```

Usage:

```
const notification = NotificationFactory.create("EMAIL");

notification.send("Your order is confirmed");
```

Output:

```
Email: Your order is confirmed
```

### **How it works**

```
Application
     |
     v
NotificationFactory
     |
     ├── EmailNotification
     ├── SmsNotification
     └── PushNotification
```

The application requests a notification object.

The factory decides which concrete object to create.

The caller does not need to know the creation details.

### **When should you use Factory?**

- Object creation involves conditions.
- Creation logic is repeated in multiple places.
- You want to hide concrete class selection.
- You expect new object types to be introduced.

### **Important interview point**

Factory is a creational pattern.

It is often used with interfaces and polymorphism.

However, a factory does not automatically guarantee the Open/Closed Principle. If adding every new type requires editing a central switch statement, that factory still needs modification.

### **Interview question**

What problem does the Factory pattern solve?

Answer: It centralizes object creation and hides the details of selecting and constructing concrete implementations.

## **Singleton Pattern**

### **The problem**

Suppose an application needs one shared configuration object.

You don't want every component to create a separate configuration instance.

A Singleton restricts a class to one instance and provides a shared access point to it.

### **Implementation**

```
class AppConfig {
    private static instance: AppConfig;

    private constructor() {}

    static getInstance(): AppConfig {
        if (!AppConfig.instance) {
            AppConfig.instance = new AppConfig();
        }

        return AppConfig.instance;
    }
}
```

Usage:

```
const config1 = AppConfig.getInstance();
const config2 = AppConfig.getInstance();

console.log(config1 === config2);
```

Output:

```
true
```

Both variables refer to the same instance.

### **Understand each part**

`private static instance`

- `static` means the property belongs to the class itself.
- It is shared rather than belonging to each individual object.
- `private` prevents outside code from accessing it directly.

`private constructor()`

\- Prevents outside code from creating an instance using `new AppConfig()`.

`getInstance()`

- Creates the instance when needed.
- Returns the existing instance on subsequent calls.

This implementation is commonly called a lazy Singleton because the instance is created only when first requested.

### **Where is Singleton useful?**

Possible examples:

- Application configuration.
- A shared logging service.
- A process-wide registry.

But use it carefully.

### **Problems with Singleton**

Singletons introduce global shared state.

This creates several risks:

- Tests become harder to isolate.
- Different parts of the application become dependent on global state.
- Hidden dependencies make code harder to understand.
- Shared mutable state can create concurrency problems in some environments.

A Singleton is not automatically the best solution for a shared service. Dependency injection is often a better option.

### **Interview question**

What is the difference between a normal class and a Singleton?

Answer: A normal class allows multiple instances. A Singleton restricts construction and exposes one shared instance.

## **Builder Pattern**

### **The problem**

Consider an employee object with several optional properties.

```
interface EmployeeData {
    name: string;
    department: string;
    email?: string;
    phone?: string;
    location?: string;
    manager?: string;
}
```

You might create an employee like this:

```
const employee: EmployeeData = {
    name: "Rahul",
    department: "Engineering",
    email: "rahul@example.com",
    location: "Hyderabad"
};
```

This is fine for simple objects.

But object creation becomes difficult when:

- There are many optional properties.
- Construction requires validation.
- Different configurations are needed.
- Creation involves multiple steps.

The Builder pattern separates object construction from the final object.

### **Implementation**

```
class EmployeeBuilder {
    private employee: Partial<EmployeeData> = {};

    setName(name: string): this {
        this.employee.name = name;
        return this;
    }

    setDepartment(department: string): this {
        this.employee.department = department;
        return this;
    }

    setEmail(email: string): this {
        this.employee.email = email;
        return this;
    }

    setLocation(location: string): this {
        this.employee.location = location;
        return this;
    }

    build(): EmployeeData {
        if (!this.employee.name || !this.employee.department) {
            throw new Error("Name and department are required");
        }

        return this.employee as EmployeeData;
    }
}
```

Usage:

```
const employee = new EmployeeBuilder()
    .setName("Rahul")
    .setDepartment("Engineering")
    .setEmail("rahul@example.com")
    .setLocation("Hyderabad")
    .build();

console.log(employee);
```

Output:

```
{
  name: "Rahul",
  department: "Engineering",
  email: "rahul@example.com",
  location: "Hyderabad"
}
```

### **Understand method chaining**

Each setter returns:

```
return this;
```

`this` refers to the current builder object.

This allows you to call another method on the same object.

```
new EmployeeBuilder()
    .setName("Rahul")
    .setDepartment("Engineering")
    .build();
```

The `build()` method validates the supplied data and returns the final object.

### **When should you use Builder?**

- Objects have many optional properties.
- Construction has multiple steps.
- Different object configurations are required.
- You want to keep construction logic separate from business logic.

### **Interview question**

How is Builder different from Factory?

Answer:

- Factory focuses on selecting and creating an object.
- Builder focuses on constructing a complex object step by step.

# **Structural Design Patterns**

Structural patterns describe how classes and objects are connected to form larger structures.

We'll cover five common patterns:

- Adapter
- Decorator
- Facade
- Proxy
- Composite

## **Adapter Pattern**

### **The problem**

Suppose your application expects this interface:

```
interface PaymentGateway {
    pay(amount: number): void;
}
```

Your application already uses it:

```
class CheckoutService {
    constructor(private gateway: PaymentGateway) {}

    checkout(amount: number): void {
        this.gateway.pay(amount);
    }
}
```

Now the business integrates an external payment provider.

But its API looks different:

```
class ExternalPaymentProvider {
    makePayment(
        amountInPaise: number
    ): void {
        console.log(
            "External payment:",
            amountInPaise,
            "paise"
        );
    }
}
```

There are two differences:

- The method is called `makePayment()`, not `pay()`.
- The provider expects paise, not rupees.

You cannot pass this provider directly to `CheckoutService`.

Its structure does not match the required interface.

### **The solution: Adapter**

An Adapter converts one interface into another interface expected by the application.

```
class PaymentAdapter implements PaymentGateway {
    constructor(
        private provider: ExternalPaymentProvider
    ) {}

    pay(amount: number): void {
        this.provider.makePayment(amount * 100);
    }
}
```

Usage:

```
const provider = new ExternalPaymentProvider();

const adapter = new PaymentAdapter(provider);

const checkout = new CheckoutService(adapter);

checkout.checkout(500);
```

Output:

```
External payment: 50000 paise
```

### **How it works**

```
CheckoutService
       |
       v
PaymentGateway
       ^
       |
PaymentAdapter
       |
       v
ExternalPaymentProvider
```

The adapter translates the application's expected method and data into the external provider's format.

The checkout service does not need to change.

### **Real-world uses**

- Integrating third-party payment APIs.
- Connecting old systems to new systems.
- Converting one data format into another.
- Using a library with an incompatible interface.

### **Interview question**

What is the difference between Adapter and Factory?

Answer:

- Adapter makes an existing implementation compatible with an expected interface.
- Factory creates an appropriate object.

## **Decorator Pattern**

### **The problem**

Suppose you have a notification service.

```
interface NotificationService {
    send(message: string): void;
}

class EmailNotification implements NotificationService {
    send(message: string): void {
        console.log("Email sent:", message);
    }
}
```

Now you want to add logging.

Later, you also want to add encryption.

You could modify `EmailNotification` every time.

But repeatedly modifying the original class makes it harder to maintain.

### **The solution: Decorator**

A Decorator wraps an existing object and adds behavior without changing its original implementation.

First, create a logging decorator.

```
class LoggingDecorator implements NotificationService {
    constructor(
        private notification: NotificationService
    ) {}

    send(message: string): void {
        console.log("Logging:", message);

        this.notification.send(message);
    }
}
```

Now create an encryption decorator.

```
class EncryptionDecorator implements NotificationService {
    constructor(
        private notification: NotificationService
    ) {}

    send(message: string): void {
        const encryptedMessage =
            `ENCRYPTED(${message})`;

        this.notification.send(encryptedMessage);
    }
}
```

Usage:

```
const email = new EmailNotification();

const encrypted = new EncryptionDecorator(email);

const logged = new LoggingDecorator(encrypted);

logged.send("Order confirmed");
```

Output:

```
Logging: Order confirmed
Email sent: ENCRYPTED(Order confirmed)
```

### **Understand the wrapping**

The objects are arranged like this:

```
LoggingDecorator
       |
       v
EncryptionDecorator
       |
       v
EmailNotification
```

When `send()` is called:

1. LoggingDecorator logs the original message.
2. EncryptionDecorator transforms the message.
3. EmailNotification sends the transformed message.

Each decorator adds behavior and delegates to the wrapped object.

### **When should you use Decorator?**

- Adding logging to an existing service.
- Adding caching to a service.
- Adding authorization checks.
- Adding validation or encryption.
- Combining optional behaviors dynamically.

### **Decorator vs inheritance**

Inheritance adds behavior through a subclass.

Decorator adds behavior by wrapping an object.

Decorators allow combinations of behaviors without creating many subclasses.

### **Important distinction: TypeScript decorators**

TypeScript also supports decorator syntax for classes and members.

For example, `@Component` in Angular and decorators in NestJS.

That language/framework feature is related to the general idea of decoration, but it is not automatically the same implementation as the object-wrapping Decorator design pattern.

### **Interview question**

How does Decorator follow the Open/Closed Principle?

Answer: It adds new behavior by wrapping an existing object instead of modifying the original class.

## **Facade Pattern**

### **The problem**

Imagine an application that processes an online order.

To complete an order, it needs to:

- Validate inventory.
- Process payment.
- Arrange delivery.
- Send confirmation.

Without a Facade, the caller might need to coordinate all these services.

```
class InventoryService {
    checkStock(): void {
        console.log("Stock checked");
    }
}

class PaymentService {
    pay(): void {
        console.log("Payment completed");
    }
}

class DeliveryService {
    arrange(): void {
        console.log("Delivery arranged");
    }
}

class EmailService {
    sendConfirmation(): void {
        console.log("Confirmation sent");
    }
}
```

A caller might do this:

```
const inventory = new InventoryService();
const payment = new PaymentService();
const delivery = new DeliveryService();
const email = new EmailService();

inventory.checkStock();
payment.pay();
delivery.arrange();
email.sendConfirmation();
```

The caller must understand the entire workflow.

### **The solution: Facade**

A Facade provides a simple interface to a more complicated subsystem.

```
class OrderFacade {
    private inventory = new InventoryService();
    private payment = new PaymentService();
    private delivery = new DeliveryService();
    private email = new EmailService();

    placeOrder(): void {
        this.inventory.checkStock();
        this.payment.pay();
        this.delivery.arrange();
        this.email.sendConfirmation();
    }
}
```

Usage:

```
const order = new OrderFacade();

order.placeOrder();
```

Output:

```
Stock checked
Payment completed
Delivery arranged
Confirmation sent
```

The caller only needs to know:

```
order.placeOrder();
```

### **How it works**

```
       Application
            |
            v
        OrderFacade
            |
     +------+------+------+
     |      |      |      |
     v      v      v      v
 Inventory Payment Delivery Email
```

The Facade hides the complexity of coordinating multiple services.

### **When should you use Facade?**

- A subsystem has many classes.
- Callers need a simpler API.
- You want to centralize workflow coordination.
- You want to reduce direct dependencies on subsystem details.

### **Interview question**

Does Facade remove the underlying subsystem classes?

Answer: No. It provides a simpler entry point to them. The underlying classes still exist and can be used independently when needed.

## **Proxy Pattern**

### **The problem**

Suppose your application loads a large employee report.

Loading the report takes time and resources.

You don't want to load it until someone requests it.

### **The solution: Proxy**

A Proxy provides a substitute object that controls access to another object.

Example:

```
interface Report {
    display(): void;
}

class RealReport implements Report {
    constructor(private filename: string) {
        console.log("Loading report:", filename);
    }

    display(): void {
        console.log("Displaying report:", this.filename);
    }
}
```

Now create a proxy:

```
class ReportProxy implements Report {
    private realReport?: RealReport;

    constructor(private filename: string) {}

    display(): void {
        if (!this.realReport) {
            this.realReport = new RealReport(this.filename);
        }

        this.realReport.display();
    }
}
```

Usage:

```
const report = new ReportProxy("employee-report.pdf");

console.log("Report object created");

report.display();
report.display();
```

Output:

```
Report object created
Loading report: employee-report.pdf
Displaying report: employee-report.pdf
Displaying report: employee-report.pdf
```

Notice that the actual report loads only on the first call to `display()`.

This is called lazy initialization.

### **Common types of proxies**

| Proxy type       | Purpose                                 |
| ---------------- | --------------------------------------- |
| Virtual proxy    | Delays expensive object creation        |
| Protection proxy | Controls access based on permissions    |
| Caching proxy    | Stores results to avoid repeated work   |
| Remote proxy     | Represents an object available remotely |

### **Real-world examples**

- Access control before calling a service.
- Lazy loading of large resources.
- Caching API responses.
- Representing remote services.

### **Proxy vs Decorator**

They both wrap objects, but their primary intentions differ.

| Proxy                                              | Decorator                                      |
| -------------------------------------------------- | ---------------------------------------------- |
| Controls access to an object                       | Adds responsibilities or behavior              |
| May handle authorization, caching, or lazy loading | May add logging, encryption, or validation     |
| Often acts as a substitute for the original        | Enhances the original with additional behavior |

### **Interview question**

What is lazy loading in the Proxy pattern?

Answer: The proxy delays creating or loading the real object until it is needed.

## **Composite Pattern**

### **The problem**

Suppose an organization has employees and managers.

A manager can have several employees reporting to them.

Some employees are individual contributors. Others are managers with their own teams.

You want to perform an operation, such as displaying the organizational structure, without treating managers and individual employees completely differently.

### **The solution: Composite**

The Composite pattern organizes objects into a tree structure.

It lets you work with individual objects and groups of objects through a common interface.

```
interface OrganizationMember {
    showDetails(): void;
}
```

Create a leaf object:

```
class Employee implements OrganizationMember {
    constructor(private name: string) {}

    showDetails(): void {
        console.log("Employee:", this.name);
    }
}
```

Create a composite object:

```
class Manager implements OrganizationMember {
    private members: OrganizationMember[] = [];

    constructor(private name: string) {}

    add(member: OrganizationMember): void {
        this.members.push(member);
    }

    showDetails(): void {
        console.log("Manager:", this.name);

        for (const member of this.members) {
            member.showDetails();
        }
    }
}
```

Usage:

```
const manager = new Manager("Priya");

manager.add(new Employee("Rahul"));
manager.add(new Employee("Amit"));

const seniorManager = new Manager("Ananya");

seniorManager.add(manager);
seniorManager.add(new Employee("Sneha"));

seniorManager.showDetails();
```

Output:

```
Manager: Ananya
Manager: Priya
Employee: Rahul
Employee: Amit
Employee: Sneha
```

### **Understand the tree**

```
Ananya (Manager)
│
├── Priya (Manager)
│   ├── Rahul (Employee)
│   └── Amit (Employee)
│
└── Sneha (Employee)
```

A manager contains other organization members.

An employee is an individual member.

Both follow the same `OrganizationMember` interface.

### **When should you use Composite?**

- File and folder structures.
- Organization hierarchies.
- Nested UI components.
- Menu trees.
- Nested categories.

For example, a folder contains files and other folders. Both can be treated as filesystem items.

### **Interview question**

What is the difference between a leaf and a composite?

Answer:

- A leaf is an individual object with no children.
- A composite contains child objects and delegates operations to them.

# **Behavioral Design Patterns**

Behavioral patterns focus on communication between objects and how responsibilities are distributed.

We'll cover four patterns:

- Strategy
- Observer
- Command
- Template Method

## **Strategy Pattern**

### **The problem**

Suppose an application calculates employee bonuses.

Different employee categories have different bonus rules.

A simple implementation might use conditional statements:

```
class BonusCalculator {
    calculate(
        type: string,
        salary: number
    ): number {
        if (type === "MANAGER") {
            return salary * 0.20;
        }

        if (type === "DEVELOPER") {
            return salary * 0.10;
        }

        if (type === "INTERN") {
            return salary * 0.05;
        }

        return 0;
    }
}
```

As new employee categories are added, the conditional logic grows.

### **The solution: Strategy**

The Strategy pattern defines multiple interchangeable algorithms and lets the application select one.

First, define a contract.

```
interface BonusStrategy {
    calculate(salary: number): number;
}
```

Create separate strategies:

```
class ManagerBonus implements BonusStrategy {
    calculate(salary: number): number {
        return salary * 0.20;
    }
}

class DeveloperBonus implements BonusStrategy {
    calculate(salary: number): number {
        return salary * 0.10;
    }
}

class InternBonus implements BonusStrategy {
    calculate(salary: number): number {
        return salary * 0.05;
    }
}
```

Create the context:

```
class BonusCalculator {
    constructor(
        private strategy: BonusStrategy
    ) {}

    calculate(salary: number): number {
        return this.strategy.calculate(salary);
    }
}
```

Usage:

```
const managerCalculator = new BonusCalculator(
    new ManagerBonus()
);

console.log(managerCalculator.calculate(60000));
```

Output:

```
12000
```

Change the strategy:

```
const developerCalculator = new BonusCalculator(
    new DeveloperBonus()
);

console.log(developerCalculator.calculate(60000));
```

Output:

```
6000
```

### **How it works**

```
       BonusCalculator
              |
              v
        BonusStrategy
              ^
       +------+------+
       |      |      |
       v      v      v
    Manager Developer Intern
     Bonus    Bonus   Bonus
```

The calculator does not need to know how each bonus is calculated.

It delegates the calculation to the selected strategy.

### **Real-world applications**

- Payment methods.
- Sorting algorithms.
- Pricing calculations.
- Discount policies.
- Authentication methods.
- Different shipping methods.

### **Strategy vs Factory**

These patterns are often used together.

- Factory decides which object to create.
- Strategy defines the interchangeable behavior that object provides.

For example, a factory might create a `CardPayment` strategy based on a user's selection.

### **Interview question**

What problem does Strategy solve?

Answer: It allows different algorithms or behaviors to be selected and exchanged without changing the code that uses them.

## **Observer Pattern**

### **The problem**

Suppose an application has a notification system.

When an employee's profile changes, several components need to know:

- The dashboard.
- The activity log.
- The notification panel.

Without a structured mechanism, the employee service must directly call each component.

This creates tight coupling.

### **The solution: Observer**

The Observer pattern establishes a one-to-many relationship.

When one object changes state, all registered observers receive a notification.

The object being observed is often called the Subject or Publisher.

The objects receiving updates are called Observers or Subscribers.

### **Implementation**

Define the observer contract:

```
interface Observer {
    update(message: string): void;
}
```

Create observers:

```
class Dashboard implements Observer {
    update(message: string): void {
        console.log("Dashboard:", message);
    }
}

class ActivityLog implements Observer {
    update(message: string): void {
        console.log("Activity Log:", message);
    }
}

class NotificationPanel implements Observer {
    update(message: string): void {
        console.log("Notification:", message);
    }
}
```

Create the subject:

```
class EmployeeSubject {
    private observers: Observer[] = [];

    subscribe(observer: Observer): void {
        this.observers.push(observer);
    }

    unsubscribe(observer: Observer): void {
        this.observers = this.observers.filter(
            item => item !== observer
        );
    }

    notify(message: string): void {
        for (const observer of this.observers) {
            observer.update(message);
        }
    }

    updateEmployee(): void {
        console.log("Employee profile updated");

        this.notify("Employee profile changed");
    }
}
```

Usage:

```
const employee = new EmployeeSubject();

const dashboard = new Dashboard();
const activityLog = new ActivityLog();
const notifications = new NotificationPanel();

employee.subscribe(dashboard);
employee.subscribe(activityLog);
employee.subscribe(notifications);

employee.updateEmployee();
```

Output:

```
Employee profile updated
Dashboard: Employee profile changed
Activity Log: Employee profile changed
Notification: Employee profile changed
```

### **Understand the flow**

```
       EmployeeSubject
              |
              | notify()
       +------+------+------+
       |      |      |      |
       v      v      v      |
   Dashboard  Log  Notification
```

The subject does not need to know the internal implementation of its observers.

It only knows that each observer follows the `Observer` contract.

### **When should you use Observer?**

- Event notification systems.
- UI state updates.
- Real-time dashboards.
- Event-driven applications.
- Publish-subscribe mechanisms.

### **Important: Observer vs Pub/Sub**

These concepts are related but not identical.

| Observer                                | Publish-Subscribe                                                 |
| --------------------------------------- | ----------------------------------------------------------------- |
| Subject usually maintains its observers | Publishers and subscribers are often separated by an event broker |
| Direct notification is common           | Messages often pass through an intermediary                       |
| Objects have a direct relationship      | Publisher may not know subscribers                                |

### **Frontend connection**

In Vue, reactive state changes cause dependent parts of the UI to update.

Vue's reactivity system is not simply this basic Observer implementation. It uses dependency tracking and scheduling. However, the Observer concept helps explain why changes in state trigger updates in dependent consumers.

### **Interview question**

What is the difference between Observer and Strategy?

Answer:

- Strategy selects interchangeable algorithms or behaviors.
- Observer notifies multiple interested objects when an event or state change occurs.

## **Command Pattern**

### **The problem**

Suppose an application has a button to create an employee.

A button click directly calls the service:

```
employeeService.createEmployee();
```

Now the application needs:

- Undo functionality.
- Operation history.
- Delayed execution.
- Queued operations.
- Logging of user actions.

Directly calling service methods does not provide a consistent way to represent and manage operations.

### **The solution: Command**

The Command pattern turns an operation into an object.

First, define a command interface.

```
interface Command {
    execute(): void;
}
```

Create a receiver:

```
class EmployeeService {
    createEmployee(): void {
        console.log("Employee created");
    }
}
```

Create a concrete command:

```
class CreateEmployeeCommand implements Command {
    constructor(
        private service: EmployeeService
    ) {}

    execute(): void {
        this.service.createEmployee();
    }
}
```

Create an invoker:

```
class Button {
    constructor(
        private command: Command
    ) {}

    click(): void {
        this.command.execute();
    }
}
```

Usage:

```
const service = new EmployeeService();

const command = new CreateEmployeeCommand(service);

const button = new Button(command);

button.click();
```

Output:

```
Employee created
```

### **Understand the roles**

| Role             | Responsibility                    |
| ---------------- | --------------------------------- |
| Command          | Defines the operation contract    |
| Concrete command | Implements the operation          |
| Receiver         | Performs the actual business work |
| Invoker          | Triggers the command              |

Flow:

```
Button (Invoker)
      |
      v
CreateEmployeeCommand
      |
      v
EmployeeService (Receiver)
```

The button does not need to know how employee creation works.

It only executes a command.

### **Undo functionality**

A command can also provide an `undo()` operation.

For example:

```
interface ReversibleCommand {
    execute(): void;
    undo(): void;
}
```

A concrete command can store the information required to reverse its operation.

Undo is not automatically guaranteed by the Command pattern. Each operation needs a meaningful reversal strategy.

### **When should you use Command?**

- Undo and redo functionality.
- Task queues.
- Transaction-like operation management.
- Action history.
- Delayed execution.
- Macro recording.

### **Interview question**

What is the main purpose of the Command pattern?

Answer: It encapsulates a request as an object, allowing operations to be stored, queued, logged, executed later, or potentially reversed.

## **Template Method Pattern**

### **The problem**

Suppose an application generates reports in different formats.

Every report follows the same broad workflow:

1. Fetch data.
2. Process data.
3. Format the result.
4. Export the report.

However, the processing and formatting steps differ between PDF and Excel reports.

You don't want to duplicate the entire workflow in every report class.

### **The solution: Template Method**

The Template Method pattern defines the overall algorithm in a base class and allows subclasses to customize selected steps.

```
abstract class ReportGenerator {
    generate(): void {
        this.fetchData();
        this.processData();
        this.formatReport();
        this.exportReport();
    }

    fetchData(): void {
        console.log("Fetching data");
    }

    abstract processData(): void;

    abstract formatReport(): void;

    exportReport(): void {
        console.log("Exporting report");
    }
}
```

The `generate()` method defines the workflow.

Create a PDF implementation:

```
class PDFReport extends ReportGenerator {
    processData(): void {
        console.log("Processing PDF data");
    }

    formatReport(): void {
        console.log("Formatting as PDF");
    }
}
```

Create an Excel implementation:

```
class ExcelReport extends ReportGenerator {
    processData(): void {
        console.log("Processing Excel data");
    }

    formatReport(): void {
        console.log("Formatting as Excel");
    }
}
```

Usage:

```
const pdf = new PDFReport();

pdf.generate();
```

Output:

```
Fetching data
Processing PDF data
Formatting as PDF
Exporting report
```

Excel:

```
const excel = new ExcelReport();

excel.generate();
```

Output:

```
Fetching data
Processing Excel data
Formatting as Excel
Exporting report
```

### **Understand the structure**

```
        ReportGenerator
              |
       generate()
              |
       +------+------+------+
       |      |      |      |
     Fetch  Process Format Export
              ^      ^
              |      |
       +------+------+
       |             |
    PDFReport    ExcelReport
```

The base class controls the order of operations.

Subclasses customize selected steps.

### **When should you use Template Method?**

- Different implementations follow the same workflow.
- Some steps are common.
- Other steps need customization.
- You want to avoid duplicating the overall algorithm.

### **Template Method vs Strategy**

| Template Method                                | Strategy                                          |
| ---------------------------------------------- | ------------------------------------------------- |
| Uses inheritance                               | Commonly uses composition                         |
| Base class defines the algorithm structure     | Context delegates to a separate strategy          |
| Subclasses override selected steps             | Different strategy objects provide behavior       |
| Workflow order is controlled by the base class | Behavior is selected through an injected strategy |

### **Interview question**

What is the main difference between Template Method and Strategy?

Answer: Template Method uses inheritance to define a fixed algorithm structure with customizable steps. Strategy uses composition to exchange complete behavior implementations.

# **Design pattern comparison**

Here is a quick reference for all 12 patterns covered.

| Category   | Pattern         | Main purpose                               |
| ---------- | --------------- | ------------------------------------------ |
| Creational | Factory         | Centralize object creation                 |
| Creational | Singleton       | Restrict a class to one shared instance    |
| Creational | Builder         | Construct complex objects step by step     |
| Structural | Adapter         | Make incompatible interfaces work together |
| Structural | Decorator       | Add behavior by wrapping objects           |
| Structural | Facade          | Simplify access to a complex subsystem     |
| Structural | Proxy           | Control access to another object           |
| Structural | Composite       | Represent objects in tree structures       |
| Behavioral | Strategy        | Exchange algorithms or behaviors           |
| Behavioral | Observer        | Notify interested objects about changes    |
| Behavioral | Command         | Represent operations as objects            |
| Behavioral | Template Method | Define a workflow with customizable steps  |

## **Important pattern distinctions for interviews**

These comparisons are especially useful in Google-style interviews.

### **Factory vs Builder**

- Factory creates an appropriate object.
- Builder constructs a complex object step by step.

### **Adapter vs Facade**

- Adapter changes an interface to make two systems compatible.
- Facade provides a simpler interface to a complex system.

### **Decorator vs Proxy**

- Decorator adds responsibilities.
- Proxy controls access to an object.

### **Strategy vs Template Method**

- Strategy uses composition to exchange behavior.
- Template Method uses inheritance to customize steps in a fixed workflow.

### **Observer vs Command**

- Observer broadcasts notifications to interested objects.
- Command encapsulates an operation so it can be managed independently.

### **Singleton vs Dependency Injection**

- Singleton provides one shared instance.
- Dependency injection supplies dependencies from outside.

They solve different problems. A dependency-injected service does not need to be a Singleton.

## **How to identify a pattern from a problem**

| Problem statement                                             | Pattern to consider |
| ------------------------------------------------------------- | ------------------- |
| Different payment algorithms must be interchangeable          | Strategy            |
| An external API has an incompatible interface                 | Adapter             |
| Multiple components need updates when state changes           | Observer            |
| An operation needs undo and redo                              | Command             |
| Object creation has many configuration steps                  | Builder             |
| An expensive object should load only when required            | Proxy               |
| A complicated subsystem needs a simple entry point            | Facade              |
| Different objects must be organized as a tree                 | Composite           |
| Add logging without modifying the original service            | Decorator           |
| Several classes follow the same workflow with different steps | Template Method     |
| Object creation depends on a selection                        | Factory             |
| One shared instance is required                               | Singleton           |

## **A practical warning**

Do not force design patterns into every problem.

For example, if you need to create a simple employee object:

```
const employee = {
    id: 101,
    name: "Rahul"
};
```

You don't need a Factory, Builder, or Singleton.

Use a design pattern when it solves a real design problem.


# **OOP Lesson 11: Comprehensive Assessment**

# **Section A: OOP Fundamentals**

## **Question 1: What is the difference between a class and an object?**

Answer:

A class is a blueprint that defines properties and methods.

An object is an instance created from that class.

Example:

```
class Employee {
    constructor(
        public name: string,
        public salary: number
    ) {}

    display(): void {
        console.log(this.name, this.salary);
    }
}

const employee1 = new Employee("Rahul", 50000);
const employee2 = new Employee("Priya", 60000);
```

Here:

- `Employee` is the class.
- `employee1` and `employee2` are separate objects.
- Each object has its own property values.

## **Question 2: What happens when you create an object using&#x20;**`new`**?**

Answer:

The `new` operator:

1. Creates a new object.
2. Links the object to the class's prototype.
3. Calls the constructor with the supplied arguments.
4. Returns the new object, unless the constructor explicitly returns another object.

Example:

```
class Employee {
    constructor(public name: string) {}
}

const employee = new Employee("Rahul");
```

The constructor initializes the new object's `name`.

## **Question 3: What is the difference between procedural programming and OOP?**

Answer:

| Procedural programming                         | OOP                                        |
| ---------------------------------------------- | ------------------------------------------ |
| Organizes code around procedures and functions | Organizes code around objects and classes  |
| Data and operations are often separate         | Data and behavior are grouped into objects |
| Focuses on steps and operations                | Focuses on objects and their interactions  |

Both approaches are useful. JavaScript supports both.

## **Question 4: What is the difference between a constructor and a normal method?**

Answer:

| Constructor                                | Normal method               |
| ------------------------------------------ | --------------------------- |
| Initializes an object                      | Performs an operation       |
| Runs during object construction            | Runs when explicitly called |
| Has a special constructor role             | Has an ordinary method name |
| Cannot declare a return type in TypeScript | Can declare a return type   |

Example:

```
class Employee {
    constructor(public name: string) {}

    display(): void {
        console.log(this.name);
    }
}
```

`constructor()` initializes the employee. `display()` performs an operation.

# **Section B: Encapsulation and Abstraction**

## **Question 5: What is encapsulation?**

Answer:

Encapsulation combines data and related behavior within a class while controlling access to internal state.

Example:

```
class BankAccount {
    private balance = 0;

    deposit(amount: number): void {
        if (amount > 0) {
            this.balance += amount;
        }
    }

    getBalance(): number {
        return this.balance;
    }
}
```

External code cannot directly modify `balance`.

It must use the controlled `deposit()` method.

## **Question 6: What is the difference between&#x20;**`private`**,&#x20;**`protected`**, and&#x20;**`public`**?**

Answer:

| Modifier  | Accessible inside class | Accessible in subclass | Accessible externally |
| --------- | ----------------------- | ---------------------- | --------------------- |
| public    | Yes                     | Yes                    | Yes                   |
| protected | Yes                     | Yes                    | No                    |
| private   | Yes                     | No                     | No                    |

Important TypeScript detail:

TypeScript's `private` and `protected` are generally compile-time restrictions. JavaScript's `#private` fields enforce privacy at runtime.

## **Question 7: What is the difference between abstraction and encapsulation?**

Answer:

- Abstraction hides implementation details and exposes essential functionality.
- Encapsulation groups data and behavior while controlling access to internal state.

Example:

A bank account exposes `withdraw()` without revealing its internal transaction-processing logic. That is abstraction.

The account prevents direct modification of its balance. That is encapsulation.

## **Question 8: What is the difference between an abstract class and a normal class?**

Answer:

An abstract class cannot be instantiated directly.

It can contain:

- Implemented methods.
- Abstract methods.
- Properties.
- Constructors.

A normal class can be instantiated and does not have to be extended.

Example:

```
abstract class Animal {
    abstract makeSound(): void;
}

class Dog extends Animal {
    makeSound(): void {
        console.log("Bark");
    }
}
```

This is valid:

```
const dog = new Dog();
```

This is invalid:

```
const animal = new Animal();
```

## **Question 9: Does TypeScript's&#x20;**`readonly`**&#x20;make an object immutable?**

Answer:

No.

`readonly` prevents reassignment through the declared TypeScript type. It does not freeze the object at runtime.

Example:

```
interface Employee {
    readonly id: number;
    name: string;
}

const employee: Employee = {
    id: 101,
    name: "Rahul"
};

employee.name = "Amit";

// TypeScript error
employee.id = 102;
```

The object itself is not frozen.

# **Section C: Inheritance and Polymorphism**

## **Question 10: What is inheritance?**

Answer:

Inheritance allows one class to acquire and extend the behavior of another class.

Example:

```
class Employee {
    work(): void {
        console.log("Working");
    }
}

class Developer extends Employee {
    writeCode(): void {
        console.log("Writing code");
    }
}
```

`Developer` inherits `work()` and adds `writeCode()`.

## **Question 11: Why do we use&#x20;**`super()`**?**

Answer:

`super()` calls the parent class constructor.

In a derived JavaScript class, you must call `super()` before accessing `this` in the constructor.

```
class Employee {
    constructor(public name: string) {}
}

class Developer extends Employee {
    constructor(name: string, public language: string) {
        super(name);
    }
}
```

The parent constructor initializes the inherited employee state.

## **Question 12: What is method overriding?**

Answer:

Method overriding happens when a child class provides its own implementation of an inherited method.

```
class Employee {
    work(): void {
        console.log("Employee working");
    }
}

class Developer extends Employee {
    override work(): void {
        console.log("Developer writing code");
    }
}
```

Output:

```
Developer writing code
```

The `override` keyword helps TypeScript verify that the method exists in the parent class.

## **Question 13: What is polymorphism?**

Answer:

Polymorphism means one common interface or operation can represent different implementations.

```
interface Payment {
    pay(): void;
}

class UpiPayment implements Payment {
    pay(): void {
        console.log("UPI payment");
    }
}

class CardPayment implements Payment {
    pay(): void {
        console.log("Card payment");
    }
}

function processPayment(payment: Payment): void {
    payment.pay();
}

processPayment(new UpiPayment());
processPayment(new CardPayment());
```

Output:

```
UPI payment
Card payment
```

The same function works with different implementations.

## **Question 14: What is the difference between overloading and overriding?**

Answer:

| Overloading                                                        | Overriding                                     |
| ------------------------------------------------------------------ | ---------------------------------------------- |
| Multiple signatures for a method or function                       | Child class replaces inherited method behavior |
| Usually describes compile-time API selection                       | Supports runtime polymorphism                  |
| TypeScript implements overload signatures using one implementation | Uses inheritance                               |

Example of TypeScript method overloading:

```
class Calculator {
    add(a: number, b: number): number;
    add(a: string, b: string): string;

    add(a: number | string, b: number | string): number | string {
        if (typeof a === "number" && typeof b === "number") {
            return a + b;
        }

        if (typeof a === "string" && typeof b === "string") {
            return a + b;
        }

        throw new Error("Invalid arguments");
    }
}
```

TypeScript checks calls against the overload signatures. JavaScript does not have traditional method overloading based on parameter types.

## **Question 15: What is the difference between inheritance and composition?**

Answer:

- Inheritance represents an "is-a" relationship.
- Composition represents a "has-a" relationship.

Example:

```
Developer is an Employee.
Car has an Engine.
```

Composition often provides more flexibility because objects can receive replaceable dependencies rather than inheriting a fixed implementation.

# **Section D: Interfaces and Abstract Classes**

## **Question 16: What is an interface?**

Answer:

An interface defines a contract describing the properties and methods an object must provide.

```
interface Employee {
    id: number;
    name: string;
    work(): void;
}
```

A class or object must satisfy this structure when used as an `Employee`.

## **Question 17: What is structural typing?**

Answer:

Structural typing means TypeScript checks compatibility based on the required structure of an object.

```
interface Worker {
    name: string;
    work(): void;
}

const developer = {
    name: "Rahul",
    work() {
        console.log("Coding");
    }
};

function startWork(worker: Worker): void {
    worker.work();
}

startWork(developer);
```

The object does not need to explicitly declare `implements Worker`.

Its structure is sufficient.

## **Question 18: Can a class implement multiple interfaces?**

Answer:

Yes.

```
interface Printable {
    print(): void;
}

interface Scannable {
    scan(): void;
}

class Machine implements Printable, Scannable {
    print(): void {
        console.log("Printing");
    }

    scan(): void {
        console.log("Scanning");
    }
}
```

A class can implement multiple interfaces but cannot extend multiple classes.

## **Question 19: What is the difference between an interface and a type alias?**

Answer:

Both describe types, including object structures.

```
interface Employee {
    name: string;
}
```

Equivalent type alias:

```
type Employee = {
    name: string;
};
```

Important differences:

| Interface                            | Type alias                                                    |
| ------------------------------------ | ------------------------------------------------------------- |
| Can be extended using `extends`      | Can combine types using intersections                         |
| Supports declaration merging         | Does not support interface-style declaration merging          |
| Primarily describes object contracts | Can describe unions, primitives, tuples, and more             |
| Can be implemented by classes        | Object-shaped type aliases can also be implemented by classes |

## **Question 20: Does&#x20;**`implements`**&#x20;inherit methods from an interface?**

Answer:

No.

`implements` only checks whether a class satisfies the interface contract.

```
interface Employee {
    work(): void;
}

class Developer implements Employee {
    work(): void {
        console.log("Coding");
    }
}
```

The class must provide the implementation itself.

In contrast, `extends` between classes inherits implementation.

# **Section E: SOLID Principles**

## **Question 21: Explain all five SOLID principles.**

Answer:

| Principle | Meaning                                                                               |
| --------- | ------------------------------------------------------------------------------------- |
| SRP       | A class should have one cohesive responsibility                                       |
| OCP       | Software should support extension without repeated modification of stable code        |
| LSP       | Subtypes should preserve the expected behavior of their parent types                  |
| ISP       | Classes should not depend on methods they do not need                                 |
| DIP       | High-level modules should depend on abstractions rather than concrete implementations |

## **Question 22: A class handles database access, email sending, and report generation. Which principle does it violate?**

Answer: Single Responsibility Principle.

Explanation: The class has unrelated responsibilities. Each should be separated into a focused service.

## **Question 23: You add a new payment type by modifying a large switch statement. Which principle is relevant?**

Answer: Open/Closed Principle.

Explanation: Use a common payment contract and separate implementations so new payment methods can be added with less modification to existing logic.

## **Question 24: A subclass throws an error for a method that its parent promises to support. Which principle is violated?**

Answer: Liskov Substitution Principle.

Explanation: The subclass cannot safely replace the parent where the expected behavior is required.

## **Question 25: A class implements ten methods but only uses two. Which principle is relevant?**

Answer: Interface Segregation Principle.

Explanation: Split the large interface into smaller, focused interfaces.

## **Question 26: A service directly creates a concrete database connection. Which principle is at risk?**

Answer: Dependency Inversion Principle.

Explanation: The service depends directly on a technical implementation. A database abstraction supplied through dependency injection reduces this coupling.

## **Question 27: What is the difference between SRP and ISP?**

Answer:

- SRP concerns the responsibilities of a class.
- ISP concerns the size and responsibilities of interfaces.

SRP prevents classes from doing unrelated work. ISP prevents consumers from depending on unnecessary operations.

## **Question 28: Does SOLID mean creating an interface for every class?**

Answer:

No.

Create abstractions when they provide a useful boundary, replaceable behavior, or clearer design. Unnecessary interfaces increase complexity.

# **Section F: Coupling, Cohesion, and Dependency Injection**

## **Question 29: What is coupling?**

Answer:

Coupling measures how strongly one module depends on another.

Low coupling is preferred because changes to one module are less likely to affect others.

## **Question 30: What is cohesion?**

Answer:

Cohesion measures how closely related the responsibilities inside a module are.

High cohesion is preferred because the module has a clear purpose.

## **Question 31: What is the ideal combination of coupling and cohesion?**

Answer:

Low coupling and high cohesion.

Low coupling reduces unnecessary dependencies between modules. High cohesion keeps related responsibilities together.

## **Question 32: What is dependency injection?**

Answer:

Dependency injection is a technique in which an object receives its dependencies from outside rather than creating them internally.

```
class EmployeeService {
    constructor(private logger: Logger) {}
}

const service = new EmployeeService(new ConsoleLogger());
```

The logger is injected through the constructor.

## **Question 33: What are the three common types of dependency injection?**

Answer:

- Constructor injection: dependency supplied during construction.
- Setter injection: dependency supplied through a setter after construction.
- Method injection: dependency supplied as a method argument.

Constructor injection is generally preferred for required dependencies.

## **Question 34: What is the difference between dependency injection and dependency inversion?**

Answer:

Dependency Inversion is a design principle. Dependency Injection is a technique.

DIP encourages depending on abstractions. DI supplies the actual dependency from outside.

## **Question 35: What is a mock object?**

Answer:

A mock is a test double that replaces a real dependency and often records or verifies interactions.

For example, a mock email service allows you to test employee creation without sending an actual email.

## **Question 36: What is the difference between a stub and a mock?**

Answer:

- A stub returns predefined responses.
- A mock records or verifies expected interactions.

Both replace real dependencies during testing.

# **Section G: Design Patterns**

## **Question 37: What are the three categories of design patterns?**

Answer:

- Creational: object creation.
- Structural: relationships between objects and classes.
- Behavioral: communication and distribution of responsibilities.

## **Question 38: Which pattern centralizes object creation?**

Answer: Factory.

Example: A notification factory creates an email, SMS, or push notification based on the requested type.

## **Question 39: Which pattern restricts a class to one shared instance?**

Answer: Singleton.

Explanation: It controls object creation and provides a shared access point. Use it carefully because global shared state makes testing and maintenance harder.

## **Question 40: What is the difference between Factory and Builder?**

Answer:

- Factory selects and creates an object.
- Builder constructs a complex object through multiple steps.

## **Question 41: Which pattern makes an incompatible external API work with your application?**

Answer: Adapter.

Explanation: It translates the external API's interface into the interface expected by your application.

## **Question 42: Which pattern adds behavior by wrapping an existing object?**

Answer: Decorator.

Example: Adding logging or encryption around an email notification service.

## **Question 43: Which pattern simplifies access to a complex subsystem?**

Answer: Facade.

Example: A single `placeOrder()` method coordinates inventory, payment, delivery, and confirmation.

## **Question 44: Which pattern controls access to another object?**

Answer: Proxy.

Examples include lazy loading, access control, and caching.

## **Question 45: Which pattern represents objects in a tree structure?**

Answer: Composite.

Example: A folder contains files and other folders. Both follow a common filesystem-item contract.

## **Question 46: Which pattern allows interchangeable algorithms?**

Answer: Strategy.

Example: Different payment methods or bonus calculation policies.

## **Question 47: Which pattern notifies multiple objects when an event occurs?**

Answer: Observer.

Example: When employee details change, the dashboard, activity log, and notification panel receive updates.

## **Question 48: Which pattern represents an operation as an object?**

Answer: Command.

Example: A user action is represented as a command object, making it easier to queue, log, execute, or undo.

## **Question 49: Which pattern defines an algorithm's overall workflow but lets subclasses customize selected steps?**

Answer: Template Method.

Explanation: The base class defines the sequence, while subclasses implement specific operations.

## **Question 50: What is the difference between Strategy and Template Method?**

Answer:

Strategy uses composition to exchange complete behaviors.

Template Method uses inheritance to customize selected steps within a fixed algorithm.

# **Section H: Code Reading and Output Prediction**

These questions test whether you understand how OOP behaves in actual TypeScript code.

## **Question 51: Predict the output.**

```
class Employee {
    constructor(public name: string) {}

    display(): void {
        console.log(this.name);
    }
}

class Developer extends Employee {
    display(): void {
        console.log("Developer:", this.name);
    }
}

const employee: Employee = new Developer("Rahul");

employee.display();
```

Answer:

```
Developer: Rahul
```

Explanation:

The variable is typed as `Employee`, but the actual object is a `Developer`.

JavaScript uses the actual object's method implementation at runtime.

This is runtime polymorphism.

## **Question 52: Predict the output.**

```
class Counter {
    static count = 0;

    constructor() {
        Counter.count++;
    }
}

const a = new Counter();
const b = new Counter();
const c = new Counter();

console.log(Counter.count);
```

Answer:

```
3
```

Explanation:

`count` is static, so it belongs to the class rather than individual objects.

Each constructor call increments the same shared property.

## **Question 53: Predict the output.**

```
class Parent {
    display(): void {
        console.log("Parent");
    }
}

class Child extends Parent {
    display(): void {
        super.display();
        console.log("Child");
    }
}

new Child().display();
```

Answer:

```
Parent
Child
```

Explanation:

`super.display()` invokes the parent's method first. The child then executes its own additional statement.

## **Question 54: Identify the problem.**

```
class Employee {
    private salary = 50000;
}

const employee = new Employee();

console.log(employee.salary);
```

Answer:

TypeScript compilation error.

Explanation:

`salary` is private and cannot be accessed from outside the class.

A public getter would provide controlled access.

## **Question 55: Predict the output.**

```
interface Logger {
    log(message: string): void;
}

class ConsoleLogger implements Logger {
    log(message: string): void {
        console.log(message);
    }
}

class Service {
    constructor(private logger: Logger) {}

    run(): void {
        this.logger.log("Service running");
    }
}

const service = new Service(new ConsoleLogger());

service.run();
```

Answer:

```
Service running
```

Explanation:

`ConsoleLogger` satisfies the `Logger` interface. The service receives it through constructor injection.

## **Question 56: Identify the design problem.**

```
class PaymentService {
    pay(): void {
        console.log("Payment");
    }

    sendEmail(): void {
        console.log("Email");
    }

    generateReport(): void {
        console.log("Report");
    }
}
```

Answer:

The class violates SRP.

Explanation:

Payment processing, email communication, and report generation are separate responsibilities. They should be separated into focused classes or services.

## **Question 57: What happens here?**

```
interface Animal {
    makeSound(): void;
}

class Dog {
    makeSound(): void {
        console.log("Bark");
    }
}

function makeAnimalSound(animal: Animal): void {
    animal.makeSound();
}

makeAnimalSound(new Dog());
```

Answer:

```
Bark
```

Explanation:

TypeScript uses structural typing. `Dog` has the required method, so it satisfies the `Animal` structure without explicitly implementing the interface.

# **Section I: Real-World Design Scenarios**

These are closer to practical software engineering interview questions.

## **Question 58: Design a payment system supporting UPI, cards, and wallets.**

Answer:

Use Strategy.

Define a common contract:

```
interface PaymentStrategy {
    pay(amount: number): void;
}
```

Create implementations:

```
class UpiPayment implements PaymentStrategy {
    pay(amount: number): void {
        console.log("UPI:", amount);
    }
}

class CardPayment implements PaymentStrategy {
    pay(amount: number): void {
        console.log("Card:", amount);
    }
}

class WalletPayment implements PaymentStrategy {
    pay(amount: number): void {
        console.log("Wallet:", amount);
    }
}
```

Create a context:

```
class Checkout {
    constructor(
        private payment: PaymentStrategy
    ) {}

    process(amount: number): void {
        this.payment.pay(amount);
    }
}
```

This design supports different payment methods without putting all payment logic inside one class.

## **Question 59: An application uses an external API with a different method name and data format. What would you use?**

Answer: Adapter.

Explanation:

Create an adapter that translates the external API into the interface your application expects.

This avoids changing the existing application code.

## **Question 60: An application has several components that need updates whenever employee data changes. What would you use?**

Answer: Observer.

Explanation:

Register the components as observers. When employee data changes, notify all registered observers.

## **Question 61: You need to add caching to an existing service without modifying its original implementation. What would you consider?**

Answer: Decorator.

Explanation:

Wrap the existing service with a caching layer. The decorator checks the cache before delegating to the original service.

A caching proxy is another possible design if controlling access to the original service is the main intention. The distinction depends on the design goal.

## **Question 62: A complex checkout process requires inventory validation, payment, shipping, and notification. The caller should use one method. Which pattern?**

Answer: Facade.

Explanation:

A checkout facade coordinates the subsystem services and exposes a simple operation such as `placeOrder()`.

## **Question 63: A large PDF should load only when the user opens it. Which pattern?**

Answer: Proxy.

Explanation:

A virtual proxy delays loading the actual PDF until it is requested.

## **Question 64: A file system contains folders and files. Both should support a common operation such as displaying their details. Which pattern?**

Answer: Composite.

Explanation:

A file is a leaf. A folder is a composite that contains other filesystem items.

## **Question 65: A report-generation process follows the same steps, but PDF and Excel reports have different formatting logic. Which pattern?**

Answer: Template Method.

Explanation:

The base class defines the report workflow. Subclasses implement format-specific steps.

## **Question 66: A user action must be queued and later executed. Which pattern?**

Answer: Command.

Explanation:

Represent the action as a command object. Store it in a queue and execute it when required.

# **Section J: Practical Design and Debugging**

## **Question 67: Identify the SOLID violation and improve the design.**

```
class NotificationService {
    sendEmail(message: string): void {
        console.log("Email:", message);
    }

    sendSms(message: string): void {
        console.log("SMS:", message);
    }

    sendPush(message: string): void {
        console.log("Push:", message);
    }
}
```

Answer:

The design risks violating OCP because adding new notification types requires modifying the existing class.

A better design:

```
interface Notification {
    send(message: string): void;
}

class EmailNotification implements Notification {
    send(message: string): void {
        console.log("Email:", message);
    }
}

class SmsNotification implements Notification {
    send(message: string): void {
        console.log("SMS:", message);
    }
}

class PushNotification implements Notification {
    send(message: string): void {
        console.log("Push:", message);
    }
}
```

Now each notification implementation follows the same contract.

A service can receive the selected notification through dependency injection.

## **Question 68: Identify the LSP problem.**

```
class Account {
    withdraw(amount: number): void {
        console.log("Withdrawal successful");
    }
}

class ReadOnlyAccount extends Account {
    withdraw(amount: number): void {
        throw new Error("Withdrawal not allowed");
    }
}
```

Answer:

`ReadOnlyAccount` cannot safely replace `Account` when callers expect withdrawal to work.

The parent contract promises withdrawal behavior, but the child breaks it.

A better design separates accounts with and without withdrawal capabilities.

```
interface Account {
    getBalance(): number;
}

interface WithdrawableAccount extends Account {
    withdraw(amount: number): void;
}
```

Now only accounts that support withdrawal implement `WithdrawableAccount`.

## **Question 69: Improve this tightly coupled design.**

```
class MySQLDatabase {
    save(data: string): void {
        console.log("Saved to MySQL:", data);
    }
}

class EmployeeService {
    private database = new MySQLDatabase();

    saveEmployee(data: string): void {
        this.database.save(data);
    }
}
```

Answer:

Introduce a database abstraction and inject the dependency.

```
interface Database {
    save(data: string): void;
}

class MySQLDatabase implements Database {
    save(data: string): void {
        console.log("Saved to MySQL:", data);
    }
}

class EmployeeService {
    constructor(private database: Database) {}

    saveEmployee(data: string): void {
        this.database.save(data);
    }
}
```

Now another database implementation can be supplied without changing `EmployeeService`.

This improves loose coupling and follows DIP.

## **Question 70: How would you test&#x20;**`EmployeeService`**&#x20;without using a real database?**

Answer:

Inject a fake database.

```
class FakeDatabase implements Database {
    savedData: string[] = [];

    save(data: string): void {
        this.savedData.push(data);
    }
}

const fakeDatabase = new FakeDatabase();

const service = new EmployeeService(fakeDatabase);

service.saveEmployee("Rahul");

console.log(fakeDatabase.savedData);
```

Output:

```
["Rahul"]
```

Explanation:

The fake database records the data in memory. No real database connection is required.

A testing framework would normally verify this using assertions.

# **Section K: Advanced Concept Checks**

## **Question 71: Are JavaScript classes internally based on prototypes?**

Answer: Yes.

JavaScript classes provide class syntax, but inheritance and shared instance methods use the prototype system.

## **Question 72: Does TypeScript interface inheritance create JavaScript inheritance?**

Answer: No.

Interfaces are removed during compilation. Interface extension is a compile-time type relationship.

## **Question 73: What is the difference between&#x20;**`extends`**&#x20;and&#x20;**`implements`**?**

Answer:

- Class `extends` inherits from another class.
- Interface `extends` combines interface contracts.
- Class `implements` checks whether the class satisfies an interface contract.

## **Question 74: Can composition completely replace inheritance?**

Answer: No.

Composition is often more flexible for code reuse, but inheritance is appropriate when there is a genuine subtype relationship and the child preserves the parent's behavior.

## **Question 75: Can a class have high cohesion but still be tightly coupled?**

Answer: Yes.

Example:

An `EmployeeRepository` might have one clear responsibility, but if it directly creates a specific database connection, it is still tightly coupled to that implementation.

Cohesion and coupling measure different things.

## **Question 76: Can a design pattern introduce unnecessary complexity?**

Answer: Yes.

Using a Factory, Builder, or multiple interfaces for a simple object can make code harder to understand.

Choose patterns based on actual design needs.


# **OOP Advanced Topics**

## **UML class diagrams**

UML stands for Unified Modeling Language. Developers use UML diagrams to describe software structure and behavior.

A class diagram shows:

- Classes
- Attributes (data)
- Methods (operations)
- Relationships between classes

### **Class structure**

A UML class box has three sections:

```
+---------------------------+
|          Employee         |
+---------------------------+
| - id: number              |
| - name: string            |
| - salary: number          |
+---------------------------+
| + getDetails(): string    |
| + increaseSalary(): void  |
+---------------------------+
```

The symbols indicate visibility:

| Symbol | Meaning   |
| ------ | --------- |
| `+`    | Public    |
| `-`    | Private   |
| `#`    | Protected |

For example:

```
class Employee {
  private id: number;
  public name: string;
  protected salary: number;

  constructor(id: number, name: string, salary: number) {
    this.id = id;
    this.name = name;
    this.salary = salary;
  }

  public getDetails(): string {
    return `${this.name}: ${this.salary}`;
  }
}
```

- `id` is private.
- `name` is public.
- `salary` is protected.
- `getDetails()` is public.

## **UML relationship notation**

Relationships describe how classes connect.

| Relationship | UML notation                    | Meaning          |
| ------------ | ------------------------------- | ---------------- |
| Inheritance  | Solid line with hollow triangle | IS-A             |
| Association  | Solid line                      | Knows or uses    |
| Aggregation  | Solid line with hollow diamond  | Weak whole-part  |
| Composition  | Solid line with filled diamond  | Strong ownership |
| Dependency   | Dashed line with arrow          | Temporarily uses |

Example:

```
          +-------------+
          |   Person    |
          +-------------+
                 |
                 | association
                 |
          +-------------+
          |  Company    |
          +-------------+
```

A person works for a company. Both objects have independent lifecycles.

### **Multiplicity**

Multiplicity describes how many objects participate in a relationship.

| Notation      | Meaning              |
| ------------- | -------------------- |
| `1`           | Exactly one          |
| `0..1`        | Zero or one          |
| `*` or `0..*` | Zero or many         |
| `1..*`        | One or many          |
| `2..5`        | Between two and five |

Example:

```
Department 1 -------- 0..* Employee
```

One department has zero or more employees. Each employee belongs to exactly one department in this model.

Multiplicity describes the intended design. It does not automatically enforce the relationship in TypeScript.

## **Association vs aggregation vs composition**

These three relationships often appear in OOP interviews.

### **Association**

Association means two objects are connected or interact.

Example: A doctor treats a patient.

```
class Patient {
  constructor(public name: string) {}
}

class Doctor {
  treat(patient: Patient): void {
    console.log(`Treating ${patient.name}`);
  }
}
```

The doctor uses the patient object. Neither object owns the other's lifecycle.

### **Aggregation**

Aggregation represents a whole-part relationship where the parts exist independently of the whole.

Example: A team has players. A player still exists if the team is dissolved.

```
class Player {
  constructor(public name: string) {}
}

class Team {
  constructor(public players: Player[]) {}
}

const player1 = new Player("Arun");
const player2 = new Player("Meera");

const team = new Team([player1, player2]);
```

The players are created independently and passed into the team.

### **Composition**

Composition represents stronger ownership. The whole controls the lifecycle of its parts as part of the design.

Example: An order contains order items. An order item belongs to that order.

```
class OrderItem {
  constructor(
    public productName: string,
    public quantity: number
  ) {}
}

class Order {
  private items: OrderItem[];

  constructor() {
    this.items = [];
  }

  addItem(productName: string, quantity: number): void {
    this.items.push(new OrderItem(productName, quantity));
  }
}
```

The `Order` creates and manages its own `OrderItem` objects.

Important distinction: JavaScript and TypeScript do not enforce composition or aggregation as special language features. These terms describe the design and ownership relationship.

### **Quick comparison**

| Relationship | Ownership            | Can the part exist independently? |
| ------------ | -------------------- | --------------------------------- |
| Association  | No ownership implied | Yes                               |
| Aggregation  | Weak ownership       | Yes                               |
| Composition  | Strong ownership     | Usually not within that model     |

Interview question: A university has departments. Departments can continue to exist even if a particular university object is removed from the application. Which relationship fits?

Answer: Aggregation. The department has an independent lifecycle in this design.

## **Runtime method dispatch**

Runtime dispatch determines which overridden method runs when you call a method through an object reference.

Consider:

```
class Animal {
  speak(): void {
    console.log("Animal sound");
  }
}

class Dog extends Animal {
  speak(): void {
    console.log("Bark");
  }
}

class Cat extends Animal {
  speak(): void {
    console.log("Meow");
  }
}

const animals: Animal[] = [
  new Dog(),
  new Cat()
];

for (const animal of animals) {
  animal.speak();
}
```

Output:

```
Bark
Meow
```

Why?

- The variable `animal` has the TypeScript type `Animal`.
- The first object is a `Dog`.
- The second object is a `Cat`.
- JavaScript looks up the method on the actual object's prototype chain.
- The overridden method on the actual object runs.

This is dynamic dispatch, also called runtime polymorphism.

### **How JavaScript finds a method**

When you execute:

```
const dog = new Dog();
dog.speak();
```

JavaScript checks:

1. Does `dog` have its own `speak` property?
2. If not, does `Dog.prototype` have `speak`?
3. If not, does `Animal.prototype` have `speak`?
4. Continue up the prototype chain until it finds the method or reaches `null`.

Since `Dog.prototype` contains `speak`, JavaScript runs that method.

### **The role of&#x20;**`super`

```
class Animal {
  speak(): void {
    console.log("Animal sound");
  }
}

class Dog extends Animal {
  speak(): void {
    super.speak();
    console.log("Bark");
  }
}

new Dog().speak();
```

Output:

```
Animal sound
Bark
```

`super.speak()` calls the parent class implementation.

### **Important TypeScript distinction**

TypeScript checks types during development and compilation. It does not change JavaScript's runtime method lookup.

```
const animal: Animal = new Dog();
animal.speak();
```

The declared type is `Animal`, but the actual object is a `Dog`. Therefore, `Dog.speak()` runs.

Interview question: What is the difference between method overloading and method overriding?

Answer:

- Overloading means providing multiple call signatures for a method, usually with different parameter types or counts.
- Overriding means a child class provides its own implementation of an inherited method.
- TypeScript supports overload signatures, but JavaScript does not have traditional runtime method overloading.
- Overriding relies on runtime method dispatch.

## **Object identity, equality, and copying**

These concepts matter when you work with objects, arrays, state management, and data structures.

### **Object identity**

Two objects with identical properties are still two different objects.

```
const employee1 = {
  id: 101,
  name: "Ravi"
};

const employee2 = {
  id: 101,
  name: "Ravi"
};

console.log(employee1 === employee2);
```

Output:

```
false
```

Why?

Each object occupies a separate location in memory. The `===` operator compares their references, not their property values.

Now consider:

```
const employee3 = employee1;

console.log(employee1 === employee3);
```

Output:

```
true
```

Both variables refer to the same object.

Reference illustration

```
employee1 ─────┐
               ├────> { id: 101, name: "Ravi" }
employee3 ─────┘

employee2 ──────────> { id: 101, name: "Ravi" }
```

### **Value equality vs reference equality**

- Value equality: Two objects contain equivalent data.
- Reference equality: Two variables point to the same object.

JavaScript's `===` checks reference identity for objects. It does not perform deep value comparison.

### **Shallow copying**

A shallow copy creates a new outer object but keeps references to nested objects.

```
const employee = {
  name: "Ravi",
  address: {
    city: "Hyderabad"
  }
};

const copy = { ...employee };

console.log(employee === copy);
console.log(employee.address === copy.address);
```

Output:

```
false
true
```

The outer objects differ. Their nested `address` objects are shared.

This creates a side effect:

```
copy.address.city = "Bengaluru";

console.log(employee.address.city);
```

Output:

```
Bengaluru
```

Changing the nested object through `copy` also changes what you see through `employee`.

### **Deep copying**

A deep copy creates independent copies of nested data too.

For supported data types, JavaScript provides `structuredClone()`:

```
const employee = {
  name: "Ravi",
  address: {
    city: "Hyderabad"
  }
};

const copy = structuredClone(employee);

copy.address.city = "Bengaluru";

console.log(employee.address.city);
console.log(copy.address.city);
```

Output:

```
Hyderabad
Bengaluru
```

The nested objects are independent.

Important limitations:

- `structuredClone()` supports many built-in data types, including `Date`, `Map`, and `Set`.
- It does not clone functions or DOM nodes.
- It throws a `DataCloneError` for unsupported values.
- It does not preserve custom class prototypes and methods as normal class instances.

### **Why JSON copying is limited**

You might see this technique:

```
const copy = JSON.parse(JSON.stringify(employee));
```

It works for simple JSON-compatible data, but it has limitations:

- `Date` values become strings.
- `undefined` properties are omitted.
- Functions are omitted.
- `Map` and `Set` do not retain their original structure.
- Circular references cause an error.
- Special numeric values such as `NaN` become `null`.

Interview question: What is the difference between `const copy = employee` and `const copy = {...employee}`?

Answer:

- `const copy = employee` copies the reference. Both variables point to the same object.
- `{...employee}` creates a new outer object.
- The spread copy is shallow, so nested objects remain shared.

## **Immutability and defensive copying**

An immutable object is an object whose state does not change after creation.

Why is immutability useful?

- It reduces accidental side effects.
- It makes state changes easier to track.
- It simplifies debugging.
- It helps predictable updates in applications.
- It reduces some concurrency-related risks.

### `readonly`**&#x20;in TypeScript**

```
class Employee {
  constructor(
    public readonly id: number,
    public name: string
  ) {}
}

const employee = new Employee(101, "Ravi");

employee.name = "Rahul";  // Allowed
employee.id = 102;        // TypeScript error
```

`readonly` prevents reassignment through the TypeScript type system.

But it does not freeze the object at runtime.

### `Object.freeze()`

```
const employee = {
  id: 101,
  name: "Ravi"
};

Object.freeze(employee);

employee.name = "Rahul";

console.log(employee.name);
```

In strict mode, modifying a frozen property throws a `TypeError`. Otherwise, the modification is silently ignored. The original value remains `"Ravi"`.

However, `Object.freeze()` is shallow.

```
const employee = {
  name: "Ravi",
  address: {
    city: "Hyderabad"
  }
};

Object.freeze(employee);

employee.address.city = "Bengaluru";

console.log(employee.address.city);
```

Output:

```
Bengaluru
```

The outer object is frozen, but its nested `address` object is not.

### **Defensive copying**

Defensive copying protects an object's internal state from external modification.

Consider this design:

```
class Department {
  private employees: string[];

  constructor(employees: string[]) {
    this.employees = [...employees];
  }

  getEmployees(): string[] {
    return [...this.employees];
  }
}

const names = ["Ravi", "Meera"];

const department = new Department(names);

names.push("Arun");

console.log(department.getEmployees());
```

Output:

```
["Ravi", "Meera"]
```

The constructor copied the input array. External changes to `names` do not affect the internal array.

The getter also returns a copy:

```
const result = department.getEmployees();
result.push("Arun");

console.log(department.getEmployees());
```

Output:

```
["Ravi", "Meera"]
```

The caller cannot modify the internal array through the returned value.

This example contains strings, which are primitive values. If the array contains objects, a shallow copy still shares those nested object references. You would need a suitable deeper copy or immutable object design.

Interview question: Does `Object.freeze()` make an object deeply immutable?

Answer: No. It freezes only the object's own properties. Nested objects remain mutable unless you freeze them separately or use another deep-immutability strategy.

## **Object invariants and error handling**

An invariant is a condition that must remain true throughout an object's valid lifetime.

Example: A bank account balance must never be negative.

### **Without validation**

```
class BankAccount {
  balance: number;

  constructor(balance: number) {
    this.balance = balance;
  }

  withdraw(amount: number): void {
    this.balance -= amount;
  }
}

const account = new BankAccount(1000);

account.withdraw(1500);

console.log(account.balance);
```

Output:

```
-500
```

The object entered an invalid state.

### **With an invariant**

```
class BankAccount {
  private balance: number;

  constructor(initialBalance: number) {
    if (initialBalance < 0) {
      throw new Error("Initial balance cannot be negative");
    }

    this.balance = initialBalance;
  }

  withdraw(amount: number): void {
    if (amount <= 0) {
      throw new Error("Withdrawal must be positive");
    }

    if (amount > this.balance) {
      throw new Error("Insufficient balance");
    }

    this.balance -= amount;
  }

  getBalance(): number {
    return this.balance;
  }
}

const account = new BankAccount(1000);

account.withdraw(500);

console.log(account.getBalance());
```

Output:

```
500
```

The class protects its invariant by validating every operation that changes the balance.

### **Preconditions and postconditions**

These are useful concepts in object design.

| Concept       | Meaning                                           | Example                                    |
| ------------- | ------------------------------------------------- | ------------------------------------------ |
| Precondition  | Must be true before an operation                  | Withdrawal amount must be positive         |
| Postcondition | Must be true after an operation                   | Balance decreases by the withdrawal amount |
| Invariant     | Must remain true throughout the object's lifetime | Balance never becomes negative             |

### **Custom errors**

Instead of throwing a generic error, you can define a meaningful error type.

```
class InsufficientBalanceError extends Error {
  constructor() {
    super("Insufficient account balance");
    this.name = "InsufficientBalanceError";
  }
}
```

Use it inside the class:

```
if (amount > this.balance) {
  throw new InsufficientBalanceError();
}
```

Handle it:

```
try {
  account.withdraw(2000);
} catch (error) {
  if (error instanceof InsufficientBalanceError) {
    console.log("Please check your account balance");
  } else {
    throw error;
  }
}
```

Output:

```
Please check your account balance
```

### **Throwing errors vs returning results**

Use exceptions when an operation fails unexpectedly or cannot proceed normally.

Returning a result object is useful when failure is an expected outcome that callers should handle explicitly.

Example:

```
type WithdrawalResult =
  | { success: true; balance: number }
  | { success: false; message: string };

function withdraw(
  balance: number,
  amount: number
): WithdrawalResult {
  if (amount <= 0) {
    return { success: false, message: "Invalid amount" };
  }

  if (amount > balance) {
    return { success: false, message: "Insufficient balance" };
  }

  return {
    success: true,
    balance: balance - amount
  };
}
```

This uses a discriminated union. The caller checks `success` to determine which result it received.

Interview question: Why should an object's fields often be private?

Answer: Private fields prevent external code from changing internal state without validation. This helps the class maintain its invariants and protects its implementation details.

## **Refactoring and design trade-offs**

Refactoring means improving code structure without changing its externally observable behavior.

You refactor to improve:

- Readability
- Maintainability
- Testability
- Reusability
- Separation of responsibilities

### **Example: A class doing too many things**

```
class EmployeeService {
  saveEmployee(employee: Employee): void {
    // Validate employee
    // Save employee to database
    // Send email
    // Generate report
  }
}
```

This class has multiple responsibilities.

It handles validation, persistence, notifications, and reporting.

A better design separates those responsibilities:

```
class EmployeeValidator {
  validate(employee: Employee): boolean {
    return employee.name.length > 0;
  }
}

class EmployeeRepository {
  save(employee: Employee): void {
    console.log("Employee saved");
  }
}

class EmailService {
  sendWelcomeEmail(employee: Employee): void {
    console.log("Welcome email sent");
  }
}

class EmployeeService {
  constructor(
    private validator: EmployeeValidator,
    private repository: EmployeeRepository,
    private emailService: EmailService
  ) {}

  createEmployee(employee: Employee): void {
    if (!this.validator.validate(employee)) {
      throw new Error("Invalid employee");
    }

    this.repository.save(employee);
    this.emailService.sendWelcomeEmail(employee);
  }
}
```

Now each class has a focused responsibility.

The service coordinates the workflow. Other classes handle specific operations.

### **Avoid overengineering**

Good OOP design does not mean creating a class for everything.

Consider these mistakes:

| Mistake                  | Problem                                       |
| ------------------------ | --------------------------------------------- |
| Too many tiny classes    | Unnecessary complexity                        |
| Inheritance everywhere   | Tight coupling between parent and child       |
| Unnecessary interfaces   | Extra abstractions without useful flexibility |
| One giant class          | Too many responsibilities                     |
| Too many design patterns | Difficult code without solving a real problem |

The goal is not maximum abstraction. The goal is a design that is easy to understand, change, and test.

### **Interview design scenario**

Question: You are designing an employee management system. It supports permanent employees, contract employees, and interns. Each employee type has different salary calculations. How would you design it?

Answer:

Use a common abstraction and polymorphism.

```
abstract class Employee {
  constructor(
    public id: number,
    public name: string
  ) {}

  abstract calculateSalary(): number;
}

class PermanentEmployee extends Employee {
  constructor(
    id: number,
    name: string,
    private monthlySalary: number,
    private bonus: number
  ) {
    super(id, name);
  }

  calculateSalary(): number {
    return this.monthlySalary + this.bonus;
  }
}

class ContractEmployee extends Employee {
  constructor(
    id: number,
    name: string,
    private hourlyRate: number,
    private hoursWorked: number
  ) {
    super(id, name);
  }

  calculateSalary(): number {
    return this.hourlyRate * this.hoursWorked;
  }
}

class Intern extends Employee {
  constructor(
    id: number,
    name: string,
    private stipend: number
  ) {
    super(id, name);
  }

  calculateSalary(): number {
    return this.stipend;
  }
}
```

Usage:

```
const employees: Employee[] = [
  new PermanentEmployee(1, "Ravi", 50000, 5000),
  new ContractEmployee(2, "Meera", 500, 80),
  new Intern(3, "Arun", 12000)
];

for (const employee of employees) {
  console.log(
    employee.name,
    employee.calculateSalary()
  );
}
```

Output:

```
Ravi 55000
Meera 40000
Arun 12000
```

This design demonstrates:

- Abstraction through the abstract `Employee` class.
- Inheritance through the employee subclasses.
- Polymorphism through `calculateSalary()`.
- Encapsulation through private salary-related fields.
- Open/Closed Principle because you can add another employee type without changing the existing subclasses.

A further improvement would be to use a salary-calculation strategy if salary rules need to change independently of employee types. Choose that design when the extra flexibility is useful.

## **OOP advanced interview questions**

### **Question: What is the difference between association and dependency?**

Answer:

- Association represents a structural relationship between objects.
- Dependency represents a class temporarily using another class to perform an operation.
- A method accepting another object as a parameter often demonstrates dependency.

### **Question: Why is composition often preferred over inheritance?**

Answer:

Composition allows a class to use separate collaborators rather than inherit their entire behavior. This reduces tight coupling and makes behavior easier to replace.

Inheritance remains useful for genuine IS-A relationships.

### **Question: What is dynamic dispatch?**

Answer:

Dynamic dispatch selects the method implementation based on the actual runtime object's type. It enables runtime polymorphism.

### **Question: What is object slicing?**

Answer:

Object slicing occurs in languages such as C++ when a derived object is copied into a base-class object by value. The derived-specific portion is lost.

JavaScript and TypeScript do not have this same value-copying behavior for ordinary class instances.

### **Question: What is defensive programming?**

Answer:

Defensive programming protects code against invalid inputs and unexpected states through validation, controlled access, error handling, and safe copying.

### **Question: What is the difference between shallow and deep immutability?**

Answer:

- Shallow immutability prevents changes to an object's direct properties.
- Deep immutability prevents changes throughout its nested object graph.

`Object.freeze()` provides shallow runtime freezing.

### **Question: When should you avoid inheritance?**

Answer:

Avoid inheritance when:

- There is no genuine IS-A relationship.
- The child class cannot safely substitute for the parent.
- The hierarchy becomes difficult to extend.
- The child overrides too much parent behavior.
- Composition provides a simpler design.

# **Compiler and Runtime Fundamentals**

We'll begin with how programming languages convert your source code into instructions a computer executes.

This topic matters in Google interviews because it connects programming languages, operating systems, computer architecture, and performance.

## **What is a compiler?**

A compiler is a program that translates source code from one language into another representation.

For example:

```
int a = 10;
int b = 20;
int sum = a + b;
```

A C compiler translates this source code into machine instructions that the processor executes.

The general flow:

```
Source Code
    |
    v
Compiler
    |
    v
Machine Code
    |
    v
Processor
```

The processor does not directly understand JavaScript, Python, Java, or C++ source code.

It executes machine instructions defined by its instruction set architecture (ISA).

### **What is an interpreter?**

An interpreter executes a program by processing its instructions through a runtime system.

A simplified interpretation flow:

```
Source Code
    |
    v
Interpreter
    |
    v
Program Execution
```

For example, a simple interpreter might:

- Read a statement.
- Understand its meaning.
- Perform the requested operation.
- Move to the next statement.

Modern language implementations often combine compilation and interpretation techniques.

## **Compiler vs interpreter**

| Feature           | Compiler                                                  | Interpreter                           |
| ----------------- | --------------------------------------------------------- | ------------------------------------- |
| Main role         | Translates code                                           | Executes code through a runtime       |
| Traditional model | Translate before execution                                | Process during execution              |
| Output            | Often produces a separate executable or intermediate code | May not produce a separate executable |
| Error detection   | Often reports errors during compilation                   | Often reports errors during execution |
| Performance       | Often enables efficient execution                         | Depends on implementation             |

Important: These are traditional models. Modern language runtimes frequently use both approaches.

For example:

- C commonly uses ahead-of-time compilation.
- Java commonly compiles source code into bytecode, then executes it on the JVM.
- JavaScript engines combine parsing, interpretation, and JIT compilation.

## **What are source code, machine code, and bytecode?**

These are different representations of a program.

### **Source code**

Source code is the code written by a developer.

```
const a = 10;
const b = 20;

console.log(a + b);
```

Humans write and understand this representation.

### **Machine code**

Machine code consists of processor instructions encoded as binary values.

For example, a CPU might execute instructions that:

- Load values into registers.
- Add values.
- Store the result.
- Call another function.

Machine code depends on the processor's instruction set architecture.

An executable built for ARM64 does not automatically run as native machine code on an x86-64 processor.

### **Bytecode**

Bytecode is an intermediate instruction representation designed for a virtual machine.

Java example:

```
public class Main {
    public static void main(String[] args) {
        int a = 10;
        int b = 20;
        System.out.println(a + b);
    }
}
```

The Java compiler (`javac`) compiles the source code into JVM bytecode.

```
Main.java
    |
    v
Java Compiler (javac)
    |
    v
Main.class (JVM Bytecode)
    |
    v
JVM
    |
    v
Machine Instructions
    |
    v
CPU
```

The JVM executes bytecode through interpretation and JIT compilation.

### **Comparison**

| Representation | Intended consumer             |
| -------------- | ----------------------------- |
| Source code    | Developers and language tools |
| Bytecode       | Virtual machine               |
| Machine code   | Processor                     |

Interview question: Is bytecode the same as machine code?

Answer: No. Bytecode targets a virtual machine. Machine code targets a processor architecture.

## **Ahead-of-time compilation and Just-in-time compilation**

There are two important compilation approaches.

### **Ahead-of-time compilation (AOT)**

AOT compilation happens before the program runs.

Example: C compilation.

```
C Source Code
     |
     v
Compiler
     |
     v
Native Executable
     |
     v
Execution
```

Advantages:

- Compilation happens before execution.
- The runtime does not need to compile the entire program during execution.
- The compiler has time to perform optimizations.

Disadvantages:

- The generated executable is generally tied to a target platform and architecture.
- Rebuilding is needed when source code changes.

### **Just-in-time compilation (JIT)**

JIT compilation happens while the program is running.

A runtime observes code execution and compiles suitable portions into machine code.

Simplified flow:

```
Source / Intermediate Code
          |
          v
       Runtime
          |
          v
      Interpreter
          |
          v
   Frequently executed code
          |
          v
      JIT Compiler
          |
          v
    Optimized Machine Code
```

JIT compilation helps improve performance for frequently executed code.

JavaScript engines such as V8 use this general approach.

### **Why does JIT help?**

Consider:

```
function add(a, b) {
  return a + b;
}

for (let i = 0; i < 1000000; i++) {
  add(i, 10);
}
```

Suppose the engine observes that `add()` repeatedly receives numbers.

It gathers runtime information and might optimize the function for numeric inputs.

If the function later receives strings, the assumptions behind the optimization might no longer hold. The engine might deoptimize the function and use a less specialized execution path.

This is one reason dynamic languages can have complex runtime performance behavior.

Interview question: What is the main difference between AOT and JIT compilation?

Answer:

- AOT compiles code before execution.
- JIT compiles code during execution.
- JIT uses runtime information to guide optimization.

## **How JavaScript executes**

JavaScript is commonly described as an interpreted language. Modern JavaScript engines use more than a simple line-by-line interpreter.

Let's use Google's V8 engine as an example. V8 powers Chrome and Node.js.

A simplified execution pipeline:

```
JavaScript Source
       |
       v
     Parser
       |
       v
       AST
       |
       v
   Bytecode
       |
       v
   Interpreter
       |
       v
 Runtime profiling
       |
       v
   JIT Compiler
       |
       v
 Optimized Machine Code
```

The exact internal pipeline changes across engine versions. The diagram shows the main concepts, not every implementation stage.

### **Step-by-step explanation**

1. You write JavaScript source code.
2. The engine parses the source code.
3. The parser builds an Abstract Syntax Tree.
4. The engine generates executable intermediate instructions, such as bytecode.
5. An interpreter executes those instructions.
6. The runtime gathers information about frequently executed code.
7. A JIT compiler optimizes suitable code.
8. The processor executes the generated machine instructions.

### **Is JavaScript compiled or interpreted?**

The accurate interview answer:

Modern JavaScript engines use a combination of parsing, interpretation, and JIT compilation. Therefore, describing JavaScript as only interpreted is an oversimplification.

## **Compilation, linking, and loading**

These are three separate stages in a traditional native executable workflow.

### **Compilation**

Compilation translates source code into object files or another intermediate representation.

Example:

```
main.c
  |
  v
Compiler
  |
  v
main.o
```

The object file contains machine code and information needed by the linker.

### **Linking**

Linking combines object files and required libraries into an executable or shared library.

Consider two files.

`main.c`

```
int add(int a, int b);

int main() {
    return add(10, 20);
}
```

`math.c`

```
int add(int a, int b) {
    return a + b;
}
```

Each file can be compiled separately.

```
main.c ──> main.o

math.c ──> math.o

main.o + math.o
       |
       v
     Linker
       |
       v
   Executable
```

The linker resolves references such as the call to `add()`.

Two common linking approaches:

| Static linking                              | Dynamic linking                                                         |
| ------------------------------------------- | ----------------------------------------------------------------------- |
| Library code is included in the executable  | Shared library is loaded separately                                     |
| Often creates larger executables            | Often reduces duplicated library code                                   |
| Library updates generally require relinking | Shared libraries can be updated independently, subject to compatibility |

### **Loading**

Loading happens when the operating system prepares a program for execution.

The loader and operating system arrange the program's memory and required dependencies.

A simplified process:

- Create the process's virtual address space.
- Map executable sections into memory.
- Load or map required shared libraries.
- Set up the stack and other runtime structures.
- Transfer control to the program's entry point.

### **Full workflow**

```
Source Code
    |
    v
Compilation
    |
    v
Object Files
    |
    v
Linking
    |
    v
Executable
    |
    v
Loading
    |
    v
Program Execution
```

Interview question: What is the difference between linking and loading?

Answer:

- Linking resolves references between object files and libraries.
- Loading prepares the executable and its dependencies for execution in memory.

## **Lexer and parser**

A compiler or language engine needs to understand the structure of source code.

Two important stages are lexical analysis and parsing.

### **Lexical analysis**

A lexer, also called a tokenizer, converts source code into tokens.

Consider:

```
const total = 10 + 20;
```

The lexer identifies tokens:

| Token   | Category            |
| ------- | ------------------- |
| `const` | Keyword             |
| `total` | Identifier          |
| `=`     | Assignment operator |
| `10`    | Numeric literal     |
| `+`     | Arithmetic operator |
| `20`    | Numeric literal     |
| `;`     | Punctuation         |

The lexer groups characters into meaningful units.

It generally ignores whitespace and comments where they are not significant to the language.

### **Parsing**

A parser takes tokens and checks whether they follow the language grammar.

For example:

```
const total = 10 + 20;
```

This is valid JavaScript syntax.

But:

```
const = total 10 +;
```

This violates JavaScript grammar and produces a syntax error.

The parser organizes valid tokens into a structured representation.

That representation is commonly an Abstract Syntax Tree.

## **Abstract Syntax Tree (AST)**

An AST represents the logical structure of source code as a tree.

Consider:

```
const total = 10 + 20;
```

A simplified AST:

```
VariableDeclaration
       |
       v
VariableDeclarator
   /          \
  v            v
Identifier   BinaryExpression
 total        /      |      \
             v       v       v
          Literal    +     Literal
            10               20
```

Notice how the AST represents the program's structure rather than preserving every character.

It records:

- A variable declaration.
- The variable name.
- An initialization expression.
- A binary addition operation.
- Two numeric literals.

### **Why does an AST matter?**

ASTs are useful for:

- Compiler transformations.
- Code optimization.
- Static analysis.
- Linters such as ESLint.
- Code formatting tools.
- Transpilers such as Babel.
- IDE features such as syntax highlighting and refactoring.

For example, a linter can inspect an AST to detect unused variables.

### **Syntax error vs runtime error**

These are different.

Syntax error:

```
const total = ;
```

The code violates the grammar. The parser rejects it.

Runtime error:

```
const user = null;

console.log(user.name);
```

The syntax is valid. The error occurs during execution because the program tries to access a property on `null`.

## **Interview questions with answers**

Question: What does a lexer do?

Answer: It converts source code characters into tokens such as keywords, identifiers, operators, and literals.

Question: What does a parser do?

Answer: It checks token sequences against the language grammar and builds a structured representation, commonly an AST.

Question: What is an AST?

Answer: An Abstract Syntax Tree represents the logical structure of source code as a tree. Compilers and developer tools use it to analyze and transform programs.

Question: What is the difference between a syntax error and a runtime error?

Answer:

- A syntax error occurs when source code violates language grammar.
- A runtime error occurs while executing syntactically valid code.

Question: Why does a linker exist?

Answer: It combines compiled object files and libraries and resolves references between them.

Question: Why does a program need a loader?

Answer: The loader prepares the executable and its dependencies for execution by arranging the required memory mappings and runtime environment.

Question: Is JavaScript converted directly into machine code?

Answer: Not necessarily. Engines such as V8 use multiple stages, including parsing, bytecode generation, interpretation, and JIT compilation.

# **Runtime Environments and Memory Execution**

A program needs more than machine instructions to run. It needs memory, function-call management, object allocation, error handling, and other runtime services.

These services are provided by a runtime environment.

This lesson connects compiler fundamentals with operating systems and JavaScript execution.

## **What is a runtime environment?**

A runtime environment provides the resources and services a program needs while executing.

Examples:

| Runtime                    | Used by                        |
| -------------------------- | ------------------------------ |
| Node.js                    | JavaScript outside the browser |
| Browser JavaScript runtime | JavaScript in web pages        |
| JVM                        | Java and other JVM languages   |
| .NET CLR                   | C# and other .NET languages    |
| Python runtime             | Python programs                |

A runtime typically handles:

- Memory allocation and management.
- Function calls.
- Garbage collection, where supported.
- Built-in libraries.
- Exception handling.
- Interaction with the operating system.
- Execution of compiled or interpreted instructions.

### **JavaScript runtime architecture**

A simplified browser JavaScript environment looks like this:

```
+--------------------------------------+
|          JavaScript Runtime          |
|                                      |
|  +-------------+   +--------------+  |
|  | Call Stack  |   |     Heap     |  |
|  +-------------+   +--------------+  |
|                                      |
|  +-------------+   +--------------+  |
|  | Web APIs    |   | Event Loop   |  |
|  +-------------+   +--------------+  |
|                                      |
|  +--------------------------------+  |
|  |       JavaScript Engine        |  |
|  +--------------------------------+  |
+--------------------------------------+
```

The JavaScript engine executes JavaScript. The browser supplies additional capabilities such as timers, DOM APIs, networking, and event handling.

Node.js provides a different set of runtime APIs, including filesystem and server networking APIs.

Important distinction: The event loop and Web APIs are not the same thing as the JavaScript engine.

## **Stack memory**

The call stack manages active function calls.

Whenever a function is called, the runtime creates a stack frame for that function.

A stack frame typically holds information such as:

- Function arguments.
- Local variables.
- Return address or continuation information.
- Other execution bookkeeping.

Consider:

```
function greet() {
  console.log("Hello");
}

function start() {
  greet();
}

start();
```

Execution:

```
1. start() is called

Call Stack:
| start |
+-------+

2. greet() is called

Call Stack:
| greet |
|-------|
| start |
+-------+

3. greet() finishes

Call Stack:
| start |
+-------+

4. start() finishes

Call Stack:
(empty)
```

The runtime removes a function's active frame when that function returns.

### **Stack frame example**

```
function calculate(a, b) {
  const sum = a + b;
  return sum;
}

function main() {
  const result = calculate(10, 20);
  console.log(result);
}

main();
```

When `calculate(10, 20)` runs, its frame contains the execution information for that call, including its parameters and local variable `sum`.

When it returns:

- Its frame is removed.
- The return value is passed back to `main()`.
- `main()` continues execution.

Output:

```
30
```

### **Recursion and stack overflow**

Consider:

```
function countDown(n) {
  console.log(n);
  countDown(n - 1);
}

countDown(5);
```

This function never reaches a stopping condition.

Each recursive call adds another active call frame.

Eventually, the runtime reaches its call-stack limit and throws an error.

Typical JavaScript error:

```
RangeError: Maximum call stack size exceeded
```

A correct recursive function needs a base case:

```
function countDown(n) {
  if (n === 0) {
    return;
  }

  console.log(n);
  countDown(n - 1);
}

countDown(5);
```

Output:

```
5
4
3
2
1
```

Interview question: Why does infinite recursion cause a stack overflow?

Answer: Every recursive call creates another active call frame. Without a base case, frames keep accumulating until the runtime reaches its stack limit.

## **Heap memory**

The heap is a memory area used for dynamically allocated data.

Objects, arrays, functions, and other dynamically allocated values are commonly stored in the heap in JavaScript engines.

Consider:

```
const employee = {
  id: 101,
  name: "Ravi"
};
```

Conceptually:

```
Stack / Execution Context        Heap

employee --------------------->  {
                                   id: 101,
                                   name: "Ravi"
                                 }
```

The variable `employee` holds a reference to the object. The object itself is allocated in heap-managed memory.

This is a conceptual model. JavaScript engines are free to optimize physical storage internally.

### **Primitive values vs objects**

```
let age = 25;

let employee = {
  name: "Ravi"
};
```

Conceptually:

```
age = 25

employee ---------------------> { name: "Ravi" }
```

Primitive values such as numbers, strings, booleans, `null`, `undefined`, `bigint`, and symbols behave as values.

Objects and functions have reference identity.

### **Reference copying**

```
const employee1 = {
  name: "Ravi"
};

const employee2 = employee1;

employee2.name = "Rahul";

console.log(employee1.name);
```

Output:

```
Rahul
```

Both variables refer to the same object.

### **Stack vs heap**

| Stack                                       | Heap                                     |
| ------------------------------------------- | ---------------------------------------- |
| Manages active function calls               | Stores dynamically allocated data        |
| Holds execution frames                      | Holds objects and other allocated values |
| Function frames are removed as calls return | Objects remain while reachable           |
| Typically managed automatically             | Managed by the runtime's memory manager  |

Do not assume every local variable physically lives on the stack. Engines optimize storage, and some values can be kept in registers or other locations.

Interview question: Does returning from a function destroy every object created inside it?

Answer: No. Returning removes the function's active execution frame. An object remains available if another reachable reference still points to it.

Example:

```
function createEmployee() {
  return {
    name: "Ravi"
  };
}

const employee = createEmployee();

console.log(employee.name);
```

Output:

```
Ravi
```

The returned object remains reachable through `employee`.

## **JavaScript execution context**

An execution context is the environment in which JavaScript code runs.

It keeps track of the information needed to execute code.

JavaScript commonly uses these execution-context categories:

- Global execution context.
- Function execution context.
- Eval execution context.

You mainly need to understand the first two.

### **Global execution context**

The global execution context is created when a JavaScript program begins execution.

Example:

```
const name = "Ravi";

function greet() {
  console.log("Hello " + name);
}

greet();
```

The global context manages the top-level execution of this script and its global lexical environment.

### **Function execution context**

Every function invocation creates a new function execution context.

```
function multiply(a, b) {
  const result = a * b;
  return result;
}

const answer = multiply(5, 4);
```

When `multiply()` is called, a new execution context is created for that invocation.

It tracks:

- Parameters `a` and `b`.
- Local variable `result`.
- The current execution position.
- The lexical environment used for variable lookup.

### **Creation phase and execution phase**

A useful simplified model describes two phases.

Creation phase:

- Establishes the function's execution environment.
- Creates bindings for parameters and local declarations.
- Establishes the `this` value according to the call.
- Sets up the lexical environment.

Execution phase:

- Runs statements.
- Evaluates expressions.
- Assigns values.
- Calls functions.
- Returns results.

Example:

```
console.log(value);

var value = 10;
```

Output:

```
undefined
```

Why?

The `var` declaration is processed when the execution environment is prepared. Its binding exists before the assignment runs, and its initial value is `undefined`.

Now consider:

```
console.log(value);

let value = 10;
```

This throws:

```
ReferenceError
```

The `let` binding exists before its declaration is evaluated, but it remains in the Temporal Dead Zone (TDZ) until execution reaches the declaration.

This is why saying all declarations are simply "hoisted with a value" is inaccurate.

## **Garbage collection**

Garbage collection (GC) is automatic memory management.

It identifies objects that the program can no longer reach and reclaims their memory.

Consider:

```
let employee = {
  name: "Ravi"
};

employee = null;
```

Initially:

```
employee ----------> { name: "Ravi" }
```

After assignment:

```
employee ----------> null

{ name: "Ravi" }     No longer referenced
```

If no other reachable reference points to the object, it becomes eligible for garbage collection.

Important: Eligible for collection does not mean collected immediately. The garbage collector decides when to reclaim the memory.

### **Reachability**

Garbage collectors commonly use reachability to determine whether objects are still needed.

An object is reachable if the runtime can follow references from its roots to that object.

Typical roots include:

- Active execution contexts.
- Global references.
- Runtime-maintained references.
- Other engine-managed roots.

Example:

```
let employee = {
  name: "Ravi"
};

let manager = employee;

employee = null;
```

Is the object eligible for collection?

No.

Why?

`manager` still references the object.

```
employee ----------> null

manager -----------------> { name: "Ravi" }
```

Now:

```
manager = null;
```

If there are no other reachable references, the object becomes eligible for collection.

## **Mark-and-sweep garbage collection**

Mark-and-sweep is a common garbage-collection technique.

It has two main phases.

### **Mark phase**

The garbage collector starts from reachable roots and marks every reachable object.

### **Sweep phase**

The collector scans allocated memory and reclaims objects that were not marked.

Example:

```
             Root
               |
               v
             Object A
             /      \
            v        v
        Object B   Object C

        Object D
```

Objects A, B, and C are reachable.

Object D is unreachable.

After marking:

```
Reachable:
A, B, C

Unreachable:
D
```

During sweeping, the memory occupied by D becomes available for reuse.

### **Circular references**

Consider:

```
let a = {};
let b = {};

a.other = b;
b.other = a;

a = null;
b = null;
```

The two objects reference each other.

An old reference-counting-only approach might struggle with this cycle.

A tracing garbage collector such as mark-and-sweep identifies that neither object is reachable from the roots.

Both become eligible for collection.

Interview question: Why is mark-and-sweep better than simple reference counting for circular references?

Answer: Reference counting alone might retain objects because each object still has an incoming reference from the other. Mark-and-sweep checks reachability from roots, so an isolated cycle is identified as unreachable.

## **Generational garbage collection**

Many garbage collectors use the generational hypothesis.

The hypothesis states:

Most objects die young. Objects that survive several collection cycles are more likely to remain alive longer.

A generational collector divides managed memory into generations.

A simplified model:

```
New Objects
     |
     v
Young Generation
     |
     | Survive collection
     v
Older Generation
     |
     | Survive more collections
     v
Long-lived Objects
```

### **Young generation**

- Stores newly allocated objects.
- Collected frequently.
- Often uses a fast copying or scavenging approach.

### **Old generation**

- Stores objects that survive long enough to be promoted.
- Usually collected less frequently.
- Collection can involve more expensive tracing and compaction techniques.

### **Why use generations?**

Consider a web page that creates temporary objects while processing user interactions.

Many of those objects become unnecessary quickly.

Collecting young objects frequently helps reclaim short-lived allocations without scanning the entire heap every time.

Exact generation layouts and algorithms vary by engine and version.

## **Memory leaks**

A memory leak occurs when a program retains objects it no longer needs.

The garbage collector cannot reclaim reachable objects, even if the application has no practical use for them.

### **Example: Unremoved event listener**

```
function setup() {
  const largeData = new Array(1000000).fill("data");

  window.addEventListener("resize", function () {
    console.log(largeData.length);
  });
}
```

The event listener closes over `largeData`.

As long as the listener remains registered, the captured data remains reachable.

If `setup()` runs repeatedly and listeners are never removed, memory usage can grow.

A safer design:

```
function setup() {
  const largeData = new Array(1000000).fill("data");

  function handleResize() {
    console.log(largeData.length);
  }

  window.addEventListener("resize", handleResize);

  return function cleanup() {
    window.removeEventListener("resize", handleResize);
  };
}

const cleanup = setup();

// Later, when no longer needed:
cleanup();
```

Other common causes of memory leaks:

- Forgotten timers.
- Unremoved event listeners.
- Unbounded caches.
- Global variables retaining large objects.
- Detached DOM elements still referenced by JavaScript.
- Long-lived closures retaining unnecessary data.

Interview question: Can JavaScript have memory leaks even with automatic garbage collection?

Answer: Yes. Garbage collection reclaims unreachable objects. If your application accidentally keeps references to objects it no longer needs, those objects remain reachable and cannot be reclaimed.

## **How the call stack and heap work together**

Let's connect the concepts.

```
function createEmployee(name) {
  const employee = {
    name: name
  };

  return employee;
}

function main() {
  const result = createEmployee("Ravi");
  console.log(result.name);
}

main();
```

Execution:

**Step 1.** The global execution context is created.

**Step 2.** `main()` is called. Its frame is pushed onto the call stack.

**Step 3.** `createEmployee("Ravi")` is called. Its frame is pushed above `main()`.

**Step 4.** An employee object is allocated in heap-managed memory.

**Step 5.** `employee` refers to that object.

**Step 6.** The function returns the object reference.

**Step 7.** The `createEmployee()` frame is removed.

**Step 8.** `result` in `main()` now refers to the same object.

**Step 9.** The program prints `"Ravi"`.

**Step 10.** `main()` returns and its frame is removed. If no other reachable reference retains the object, it becomes eligible for garbage collection.

Output:

```
Ravi
```

## **Interview questions with answers**

**What is the difference between a runtime and an engine?**

Answer:

- An engine executes the programming language.
- A runtime provides the engine along with APIs and services required by the program.
- For example, V8 is a JavaScript engine. Node.js is a JavaScript runtime built around V8 with additional capabilities.

**What is an execution context?**

Answer: It is the environment that stores the information needed to execute JavaScript code, including variable bindings, lexical environment, and execution state.

**What is the call stack?**

Answer: It is the structure used to track active function calls. Each active call has an associated stack frame.

**What is heap memory?**

Answer: It is memory used for dynamically allocated data such as objects. The runtime manages allocation and reclamation.

**When does an object become eligible for garbage collection?**

Answer: When it is no longer reachable from the program's roots.

**Does garbage collection happen immediately after an object becomes unreachable?**

Answer: No. The garbage collector decides when to run.

**What is a memory leak in JavaScript?**

Answer: It occurs when unnecessary objects remain reachable and therefore cannot be reclaimed.

**What is the generational hypothesis?**

Answer: It is the observation that most objects have short lifetimes, while objects that survive longer are more likely to remain alive.

# **Distributed Computing Fundamentals**

Distributed computing is an important part of Google's engineering interviews.

Google operates services across many machines, data centers, and geographic regions. Understanding distributed systems helps you reason about scalability, reliability, latency, and failures.

We'll start from the basics.

## **What is distributed computing?**

Distributed computing means multiple independent computers work together to complete a task or provide a service.

These computers communicate over a network.

Each computer is called a node.

Example: Imagine an online shopping application.

- One server handles user authentication.
- Another handles product information.
- Another processes payments.
- Another manages orders.
- Multiple database servers store application data.

Together, they provide one application.

```
                 Users
                   |
                   v
             Load Balancer
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Server 1 Server 2 Server 3
          |        |        |
          +--------+--------+
                   |
             Other Services
                   |
          +--------+--------+
          |        |        |
          v        v        v
        Users    Orders   Payments
        Service  Service  Service
```

Each node has its own processing resources and communicates with other nodes through the network.

### **Distributed computing vs centralized computing**

| Centralized system                                         | Distributed system                                        |
| ---------------------------------------------------------- | --------------------------------------------------------- |
| Main processing happens on one central computer or service | Processing happens across multiple nodes                  |
| Simpler coordination                                       | Requires coordination                                     |
| Limited by central resources                               | Resources can be spread across machines                   |
| Central failure can stop the system                        | Designed with redundancy, though failures remain possible |

Example:

A small application running on one server is closer to a centralized architecture.

A large application with multiple application servers, databases, and services is distributed.

## **Why do we need distributed systems?**

Imagine a website has 10 million users.

One server might not handle all requests efficiently.

You need more machines.

Distributed systems help with:

### **Scalability**

The ability to handle increasing workloads by adding resources.

Example:

A shopping website experiences heavy traffic during a sale.

You add more application servers to handle requests.

### **Availability**

The ability of a service to remain accessible when failures occur.

Example:

If one application server fails, another server continues handling requests.

### **Fault tolerance**

The ability to continue operating despite component failures.

Example:

If one database replica becomes unavailable, another replica might serve requests or take over after failover.

### **Performance**

Work can be divided among multiple machines.

Example:

A large data-processing task can be divided into smaller tasks and executed in parallel.

### **Geographic distribution**

Servers can run closer to users.

Example:

Users in India might access a nearby data center rather than a server on another continent.

This reduces network latency, although actual performance also depends on routing, capacity, and other factors.

## **Client-server architecture**

Client-server architecture is one of the most common distributed computing models.

- Client requests a service.
- Server processes the request.
- Server sends a response.

Example: Your Vue application calls a backend API.

```
Vue Application
      |
      | HTTP Request
      v
Backend Server
      |
      | Database Query
      v
Database
      |
      | Query Result
      v
Backend Server
      |
      | HTTP Response
      v
Vue Application
```

Example request:

```
GET /api/employees/101
```

Example response:

```
{
  "id": 101,
  "name": "Ravi",
  "department": "Engineering"
}
```

The client does not need to know how the backend stores or retrieves the employee.

It only needs the API contract.

### **Two-tier vs three-tier architecture**

Two-tier architecture:

```
Client Application
       |
       v
Database Server
```

The client communicates directly with the database.

Three-tier architecture:

```
Presentation Layer
       |
       v
Application Layer
       |
       v
Database Layer
```

For a typical web application:

- Presentation: Vue frontend.
- Application: Backend API.
- Database: PostgreSQL or MySQL.

The application layer handles business logic and database access.

### **Monolithic vs microservices architecture**

A monolithic application contains multiple business capabilities within one deployable application.

```
+--------------------------------+
|       Monolithic Backend       |
|                                |
|  Users | Orders | Payments     |
|                                |
|  Products | Notifications      |
+--------------------------------+
```

A microservices architecture separates business capabilities into independently deployable services.

```
          API Gateway
               |
       +-------+-------+
       |       |       |
       v       v       v
     User   Order   Payment
    Service Service Service
```

| Monolith                                            | Microservices                                |
| --------------------------------------------------- | -------------------------------------------- |
| Usually one deployable application                  | Multiple independently deployable services   |
| Simpler initial development                         | More infrastructure and coordination         |
| Often simpler transactions                          | Distributed transactions need careful design |
| Scaling often applies to the application as a whole | Services can scale independently             |
| Internal calls are often local                      | Service calls often involve networks         |

Important: Microservices are not automatically better. They introduce network failures, deployment complexity, monitoring requirements, and data consistency challenges.

Interview question: When would you choose a monolith over microservices?

Answer: For a small application or a team with limited infrastructure needs, a monolith is often simpler to develop, test, deploy, and maintain. Microservices become useful when independent deployment, scaling, or team ownership provides enough benefit to justify their complexity.

## **Communication between distributed systems**

Distributed nodes communicate over networks.

Two important communication styles are synchronous and asynchronous communication.

### **Synchronous communication**

The caller sends a request and waits for a response.

Example:

```
async function getEmployee() {
  const response = await fetch("/api/employees/101");
  const employee = await response.json();

  return employee;
}
```

The function waits for the network operation to complete before continuing after `await`.

The server processes the request and sends a response.

Advantages:

- Simple request-response model.
- Easy to understand.
- Useful when the caller needs the result immediately.

Disadvantages:

- Caller waits.
- Network delays affect response time.
- If the server is unavailable, the request fails or times out.

### **Asynchronous communication**

The sender sends a message without waiting for the receiver to finish processing it.

A message queue is commonly used.

Example: An online shopping application places an order.

```
Customer
   |
   v
Order Service
   |
   v
Message Queue
   |
   +-----------> Email Service
   |
   +-----------> Inventory Service
   |
   +-----------> Analytics Service
```

The order service publishes an event:

```
{
  "event": "OrderPlaced",
  "orderId": 501,
  "customerId": 101
}
```

Other services consume the event and perform their work.

Examples of messaging systems include:

- Apache Kafka
- RabbitMQ
- Amazon SQS
- Google Cloud Pub/Sub

Advantages:

- Reduces direct dependency between services.
- Supports background processing.
- Helps absorb temporary traffic spikes.

Disadvantages:

- Processing might happen later.
- Message ordering needs consideration.
- Duplicate delivery and retries need handling.
- Debugging workflows becomes more complex.

### **Synchronous vs asynchronous**

| Synchronous                                   | Asynchronous                                  |
| --------------------------------------------- | --------------------------------------------- |
| Caller waits for a response                   | Caller does not wait for processing to finish |
| Often request-response                        | Often message or event based                  |
| Direct dependency between caller and receiver | Often looser coupling                         |
| Useful for immediate results                  | Useful for background work                    |

## **Remote Procedure Call (RPC)**

RPC allows one computer to invoke an operation exposed by another computer.

It makes remote communication look similar to calling a local function.

Example:

```
const employee = await employeeService.getEmployee(101);
```

Conceptually, `employeeService` might communicate with a service on another machine.

The RPC framework handles:

- Request serialization.
- Network communication.
- Request routing.
- Response deserialization.
- Error handling.

### **Common RPC technologies**

- gRPC
- JSON-RPC
- Apache Thrift

### **REST vs RPC**

REST commonly models resources and uses HTTP methods.

Example:

```
GET /employees/101
```

RPC commonly models operations.

Example:

```
GetEmployee(employeeId = 101)
```

gRPC commonly uses Protocol Buffers for message serialization and HTTP/2 for transport.

Interview question: What is the difference between a local function call and an RPC?

Answer:

A local function call happens within the same process and generally uses local memory.

An RPC crosses a network boundary. It introduces latency, serialization, timeouts, connection failures, and remote-service errors.

Therefore, remote calls should never be assumed to behave like ordinary local function calls.

## **Latency and bandwidth**

These are two important network performance measurements.

### **Latency**

Latency is the time taken for data to travel from one point to another or for a request-response operation to complete.

Example:

A request takes 100 milliseconds to reach a server and return.

Its round-trip time is 100 ms.

Lower latency generally means faster responses.

### **Bandwidth**

Bandwidth is the maximum data-transfer capacity of a network connection per unit of time.

Example:

A network connection has a bandwidth of 100 Mbps.

It has a theoretical capacity of 100 megabits per second.

### **Throughput**

Throughput is the actual amount of data transferred per unit of time.

A 100 Mbps connection might deliver only 70 Mbps of actual throughput due to congestion, protocol overhead, or other constraints.

### **Comparison**

| Metric     | Meaning                   | Example  |
| ---------- | ------------------------- | -------- |
| Latency    | Time delay                | 50 ms    |
| Bandwidth  | Maximum transfer capacity | 100 Mbps |
| Throughput | Actual transfer rate      | 70 Mbps  |

### **Why does latency matter?**

Consider a service that makes five sequential remote calls.

Each call takes 100 ms.

Total network waiting time is approximately:

\\[ 5 \times 100 = 500\text{ ms} \\]

If those calls are independent and run in parallel, network waiting time might be closer to 100 ms, excluding additional overhead.

This is why reducing unnecessary sequential network calls matters in system design.

Interview question: Does increasing bandwidth always reduce latency?

Answer: No. Bandwidth increases the capacity to transfer data. Latency depends on factors such as physical distance, routing, congestion, and processing time.

## **Fault tolerance and failure handling**

Distributed systems must expect failures.

A network request might fail even when both machines are functioning.

A server might crash while processing a request.

A database might become temporarily unavailable.

### **Common failure types**

| Failure           | Meaning                                           |
| ----------------- | ------------------------------------------------- |
| Crash failure     | A node stops working                              |
| Network failure   | Communication between nodes fails                 |
| Timeout           | Response does not arrive within the expected time |
| Partial failure   | Some components fail while others continue        |
| Byzantine failure | A node behaves arbitrarily or maliciously         |

Partial failure is especially important.

In a centralized program, a failure often affects the entire process.

In a distributed system, one service might fail while other services continue operating.

### **Timeout**

A timeout limits how long a client waits for a response.

```
const controller = new AbortController();

const timeoutId = setTimeout(() => {
  controller.abort();
}, 3000);

try {
  const response = await fetch("/api/employees", {
    signal: controller.signal
  });

  console.log(await response.json());
} catch (error) {
  console.log("Request failed or timed out");
} finally {
  clearTimeout(timeoutId);
}
```

This example aborts the request after three seconds.

A timeout does not prove the server failed. The server might have completed the operation, but its response did not reach the client in time.

This creates an important distributed-systems problem.

### **Retry**

A retry attempts a failed operation again.

Example:

```
Request
   |
   v
Failed?
   |
   +---- No ----> Success
   |
   +---- Yes
          |
          v
       Retry
          |
          v
       Request
```

But retrying every failure immediately is dangerous.

It might overload an already struggling service.

Common techniques include:

- Limited retry attempts.
- Exponential backoff.
- Random jitter.
- Retry only appropriate failures.

### **Exponential backoff**

Waiting time increases after each failed attempt.

Example:

| Attempt      | Delay     |
| ------------ | --------- |
| First retry  | 1 second  |
| Second retry | 2 seconds |
| Third retry  | 4 seconds |
| Fourth retry | 8 seconds |

Jitter adds randomness to the delay. This helps prevent many clients from retrying simultaneously.

### **Circuit breaker**

A circuit breaker prevents repeated calls to a service that is failing.

It has three common states:

| State     | Behavior                                      |
| --------- | --------------------------------------------- |
| Closed    | Requests are allowed                          |
| Open      | Requests are rejected or fail fast            |
| Half-open | A limited number of test requests are allowed |

```
Closed
  |
  | Repeated failures
  v
Open
  |
  | Waiting period
  v
Half-open
  |
  +---- Success ----> Closed
  |
  +---- Failure ----> Open
```

The circuit breaker protects the failing service and prevents failures from spreading across the system.

## **Replication**

Replication means maintaining copies of data across multiple machines.

Why?

- Improve availability.
- Improve read performance.
- Provide redundancy.
- Support disaster recovery.

Example:

```
          Primary Database
                 |
          Replication
                 |
        +--------+--------+
        |                 |
        v                 v
   Replica 1          Replica 2
```

The primary accepts writes and sends changes to replicas.

Applications might read from replicas.

### **Synchronous replication**

The primary waits for the required replica acknowledgement before confirming a write.

Advantages:

- Stronger guarantees about replicated data.
- Reduced risk of losing acknowledged writes, depending on the replication protocol.

Disadvantages:

- Higher write latency.
- Writes might fail when required replicas are unavailable.

### **Asynchronous replication**

The primary confirms the write without waiting for replicas to catch up.

Advantages:

- Lower write latency.
- Primary writes are less dependent on replica availability.

Disadvantages:

- Replicas might temporarily contain stale data.
- A primary failure before replication catches up might cause data loss.

### **Replication lag**

Replication lag is the delay between a change on the primary and its availability on a replica.

Example:

1. A user updates their profile.
2. The primary stores the new name.
3. The application immediately reads from a replica.
4. The replica has not received the update yet.
5. The user sees the old name.

This is called a stale read.

## **Partitioning and sharding**

Partitioning divides a large dataset into smaller parts.

Sharding is a form of horizontal partitioning where different data partitions are stored across separate machines.

Example:

A user database contains 100 million records.

Instead of storing all records on one database server, divide them by user ID.

```
             User Database
                   |
          +--------+--------+
          |        |        |
          v        v        v
        Shard 1  Shard 2  Shard 3

        IDs       IDs       IDs
        1-33M     33-66M    66-100M
```

Each shard stores only a portion of the overall data.

### **Common sharding strategies**

Range-based sharding:

```
Shard 1: User IDs 1-1000
Shard 2: User IDs 1001-2000
Shard 3: User IDs 2001-3000
```

Hash-based sharding:

```
shard = hash(userId) % numberOfShards
```

The hash distributes records across shards.

### **Partitioning vs replication**

| Partitioning                                     | Replication                                          |
| ------------------------------------------------ | ---------------------------------------------------- |
| Divides data into separate parts                 | Copies data                                          |
| Each partition stores a subset                   | Each replica stores a copy of the replicated dataset |
| Helps distribute storage and workload            | Helps availability and read scalability              |
| Requires routing requests to the right partition | Requires managing data synchronization               |

A distributed database often uses both.

## **Consistency in distributed systems**

Consistency describes what users observe when data is updated and read across distributed nodes.

### **Strong consistency**

After a successful write, subsequent reads observe the latest committed value according to the system's consistency guarantees.

Example:

1. User changes account balance.
2. Write succeeds.
3. A subsequent read returns the updated balance.

### **Eventual consistency**

If no new updates occur and the system continues operating, replicas eventually converge to the same value.

Example:

1. User changes their profile picture.
2. The primary stores the new picture.
3. Some replicas still have the old picture.
4. Replication catches up.
5. All replicas eventually contain the new picture.

### **Read-after-write consistency**

A user who has successfully updated data should see their own update in subsequent reads.

This is especially useful for user-facing applications.

### **Comparison**

| Consistency model    | Guarantee                                                                     |
| -------------------- | ----------------------------------------------------------------------------- |
| Strong consistency   | Reads observe the latest committed value under the system's consistency model |
| Eventual consistency | Replicas converge if updates stop and the system recovers                     |
| Read-after-write     | A client sees its own successful writes in subsequent reads                   |

## **CAP theorem**

CAP theorem is a key distributed-systems interview topic.

It describes a trade-off involving three properties:

- Consistency (C)
- Availability (A)
- Partition tolerance (P)

### **Consistency**

Every successful read returns the latest committed value according to the system's consistency model.

### **Availability**

Every request to a non-failing node receives a response, although the response might not contain the latest data.

### **Partition tolerance**

The system continues operating despite network communication failures between groups of nodes.

### **The central idea**

When a network partition occurs, a distributed system must choose between:

- Preserving consistency by rejecting or delaying some requests.
- Preserving availability by responding, potentially with stale or conflicting data.

It cannot guarantee both consistency and availability during a partition in the strict CAP sense.

**CAP during a network partition**

**CP approach**

Preserve consistency. Some requests might be rejected or delayed.

**AP approach**

Preserve availability. Some responses might contain stale data or require conflict resolution.

CA is possible when there is no partition, but a distributed system designed to tolerate partitions must account for the C vs A trade-off during one.

### **Example: Bank balance**

Suppose two database replicas contain an account balance.

```
Replica A: ₹10,000
Replica B: ₹10,000
```

A network partition separates them.

A user withdraws ₹3,000 through Replica A.

Replica A now has:

```
₹7,000
```

Replica B still has:

```
₹10,000
```

If both replicas accept writes independently, the system risks conflicting account states.

A CP-oriented system might reject writes on the side unable to safely coordinate.

An AP-oriented system might continue accepting operations and reconcile conflicting updates later. This requires careful business rules because financial operations cannot safely merge like ordinary profile updates.

### **Common CAP interview mistake**

Incorrect statement: A system can choose only two of C, A, and P under all circumstances.

Better statement: CAP's trade-off becomes relevant during a network partition. A partition-tolerant system must choose how to balance consistency and availability while the partition persists.

## **Practical distributed-system scenario**

Question: A user updates their employee profile, but the frontend sometimes displays the old name immediately after the update. What might cause this?

Answer:

A possible cause is replication lag.

Workflow:

```
Frontend
   |
   v
Backend
   |
   v
Primary Database
   |
   +------> Replica Database
                  |
                  v
              Read Request
```

The write reaches the primary first. The next read reaches a replica that has not received the update yet.

Possible solutions:

- Read from the primary after a write.
- Use read-after-write routing.
- Wait for replica acknowledgement where appropriate.
- Use session consistency guarantees.

The best choice depends on latency, cost, and consistency requirements.

## **Distributed computing interview questions**

**What is horizontal scaling?**

Answer: Adding more machines or instances to handle workload.

**What is vertical scaling?**

Answer: Increasing the resources of an existing machine, such as CPU, RAM, or storage.

**What is a single point of failure?**

Answer: A component whose failure causes the entire system or a critical service to become unavailable.

**What is failover?**

Answer: Switching operations to a backup system or replica when the primary component fails.

**What is replication lag?**

Answer: The delay between a change being committed on one node and becoming available on its replicas.

**Why are retries dangerous?**

Answer: Repeated retries can overload a failing service. They can also execute an operation more than once if the first request succeeded but its response was lost.

**What is idempotency?**

Answer: An operation is idempotent if repeating it produces the same intended effect as executing it once.

Example:

```
PUT /employees/101
```

Setting an employee's department to Engineering repeatedly can be idempotent.

But:

```
POST /accounts/101/increment-balance
```

Repeating an increment operation might change the balance multiple times.

Idempotency keys help prevent duplicate processing of operations such as payments.

**What is sharding?**

Answer: Splitting data across multiple database servers so each server stores a portion of the dataset.

**What is the difference between a message queue and RPC?**

Answer:

- RPC usually involves direct request-response communication.
- A message queue allows messages to be stored and processed asynchronously.
- Queues reduce direct dependency between the sender and receiver.

**What is a distributed transaction?**

Answer: A transaction that involves multiple services or databases. It requires coordination to maintain the required business consistency.


# **Computer Science Fundamentals Comprehensive Assessment**

## **Section A: Operating Systems**

### **Process and thread management**

**Question 1. What is the difference between a process and a thread?**

Answer:

A process is an independent program in execution. It has its own virtual address space and operating-system resources.

A thread is an execution unit within a process.

| Process                                 | Thread                                        |
| --------------------------------------- | --------------------------------------------- |
| Has its own virtual address space       | Shares process address space                  |
| More expensive to create                | Generally cheaper to create                   |
| Communicates through IPC mechanisms     | Communicates through shared memory            |
| Failure isolation is generally stronger | A faulty thread can affect the entire process |

Example: A browser might use multiple processes for tabs or site isolation. Each process might contain multiple threads for different tasks.

**Question 2. Can multiple threads access the same variable? What problem can occur?**

Answer: Yes. Threads within the same process share memory.

This introduces race conditions when multiple threads access shared data without appropriate synchronization.

Example:

```
Initial counter = 0

Thread A reads counter = 0
Thread B reads counter = 0
Thread A writes counter = 1
Thread B writes counter = 1
```

Expected result: `2`

Actual result: `1`

This is a lost update.

A mutex or another suitable synchronization mechanism protects the critical section.

**Question 3. What is the difference between concurrency and parallelism?**

Answer:

- Concurrency means multiple tasks make progress during overlapping periods.
- Parallelism means multiple tasks execute simultaneously.

A single-core CPU can support concurrency through context switching.

A multicore CPU can execute multiple threads in parallel.

**Question 4. What happens during a context switch?**

Answer:

The operating system stops executing one thread or process and switches to another.

It saves the current execution state and restores the next task's state.

This includes relevant CPU registers, program counter, and scheduling information.

Context switching enables multitasking but introduces overhead.

### **CPU scheduling**

**Question 5. Three processes arrive at time 0. Calculate their average waiting time using FCFS.**

| Process | Burst time |
| ------- | ---------- |
| P1      | 5 ms       |
| P2      | 3 ms       |
| P3      | 2 ms       |

Answer:

FCFS executes processes in arrival order.

Execution:

```
0       5       8      10
|  P1   |  P2   | P3   |
```

Waiting times:

- P1 = 0 ms
- P2 = 5 ms
- P3 = 8 ms

Average waiting time:

(0+5+8)/3= 4.33 ms

**Question 6. What is the difference between preemptive and non-preemptive scheduling?**

Answer:

- Preemptive scheduling allows the operating system to interrupt a running process and assign the CPU to another process.
- Non-preemptive scheduling allows a process to continue until it finishes or voluntarily releases the CPU.

Round Robin is preemptive. Traditional FCFS is non-preemptive.

### **Synchronization and deadlocks**

**Question 7. What is a critical section?**

Answer:

A critical section is a part of a program that accesses shared resources and must be protected against unsafe concurrent access.

A correct synchronization design aims to provide:

- Mutual exclusion.
- Progress.
- Bounded waiting.

**Question 8. What are the four necessary conditions for deadlock?**

Answer:

All four must hold simultaneously for a deadlock to occur:

- Mutual exclusion: A resource cannot be shared in the required manner.
- Hold and wait: A process holds resources while waiting for others.
- No preemption: Resources cannot be forcibly taken away.
- Circular wait: A circular chain of processes waits for one another.

Breaking any one of these conditions prevents deadlock.

**Question 9. What is the difference between a mutex and a semaphore?**

Answer:

| Mutex                                | Semaphore                              |
| ------------------------------------ | -------------------------------------- |
| Primarily provides mutual exclusion  | Controls access using a counter        |
| Usually has ownership                | Generally has no ownership requirement |
| Typically allows one owner at a time | Can allow multiple concurrent accesses |

A binary semaphore has values of 0 and 1. A counting semaphore can represent multiple available resources.

### **Memory management**

**Question 10. A system uses 4 KB pages. A process accesses virtual address 10,000. Find the page number and offset.**

Answer:

Page size:

4 KB=4096 bytes

Page number:

[10000/4096]=2 

Offset:

10000-(2 * 4096)=1808

Answer

- Page number = 2
- Offset = 1808 bytes

The page table maps virtual page 2 to a physical frame.

**Question 11. What is a page fault?**

Answer:

A page fault occurs when a process accesses a virtual memory page that is not currently mapped as required in physical memory.

The operating system handles the fault.

Depending on the situation, it might:

- Load the page from storage.
- Allocate a new page.
- Update page-table entries.
- Terminate the process if the access is invalid.

**Question 12. What is thrashing?**

Answer:

Thrashing occurs when the system spends excessive time handling page faults and moving pages between memory and storage instead of executing useful work.

It often happens when active processes collectively need more memory than the available physical memory can support efficiently.

## **Section B: Database Management Systems**

### **Relational database fundamentals**

**Question 13. What is the difference between a primary key and a foreign key?**

Answer:

- A primary key uniquely identifies a row in its table.
- A foreign key establishes a relationship with a candidate key in another or the same table.

Example:

```
CREATE TABLE Departments (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(100)
);

CREATE TABLE Employees (
    employee_id INT PRIMARY KEY,
    name VARCHAR(100),
    department_id INT,
    FOREIGN KEY (department_id)
        REFERENCES Departments(department_id)
);
```

The employee's `department_id` references a department.

**Question 14. What is normalization? Why do databases need it?**

Answer:

Normalization organizes relational data to reduce redundancy and prevent modification anomalies.

Important normal forms:

| Normal form | Main requirement                                 |
| ----------- | ------------------------------------------------ |
| 1NF         | Atomic values and no repeating groups            |
| 2NF         | 1NF and no partial dependency on a candidate key |
| 3NF         | 2NF and no improper transitive dependency        |
| BCNF        | Every determinant is a candidate key             |

Normalization improves data consistency and maintainability.

**Question 15. What is the difference between DELETE, TRUNCATE, and DROP?**

Answer:

| Command  | Effect                            |
| -------- | --------------------------------- |
| DELETE   | Removes selected rows or all rows |
| TRUNCATE | Removes all rows from a table     |
| DROP     | Removes the table itself          |

Examples:

```
DELETE FROM Employees
WHERE employee_id = 101;

TRUNCATE TABLE Employees;

DROP TABLE Employees;
```

Transaction behavior and identity-reset behavior vary across database systems.

### **SQL problem solving**

Use this sample table:

| employee_id | name  | department | salary |
| ----------- | ----- | ---------- | ------ |
| 1           | Ravi  | IT         | 60000  |
| 2           | Meera | HR         | 50000  |
| 3           | Arun  | IT         | 80000  |
| 4           | Priya | HR         | 70000  |
| 5           | Kiran | IT         | 60000  |

**Question 16. Write a query to find the average salary in each department.**

Answer:

```
SELECT
    department,
    AVG(salary) AS average_salary
FROM Employees
GROUP BY department;
```

Result:

| Department | Average salary |
| ---------- | -------------- |
| IT         | 66666.67       |
| HR         | 60000          |

Explanation:

`GROUP BY` creates groups based on department. `AVG()` calculates the average salary within each group.

**Question 17. Write a query to find departments whose average salary exceeds 60,000.**

Answer:

```
SELECT
    department,
    AVG(salary) AS average_salary
FROM Employees
GROUP BY department
HAVING AVG(salary) > 60000;
```

Result:

| Department | Average salary |
| ---------- | -------------- |
| IT         | 66666.67       |

Explanation:

`HAVING` filters groups after grouping and aggregation.

`WHERE` filters individual rows before grouping.

**Question 18. Find the second-highest distinct salary.**

Answer:

```
SELECT MAX(salary) AS second_highest
FROM Employees
WHERE salary < (
    SELECT MAX(salary)
    FROM Employees
);
```

Result:

```
70000
```

Explanation:

- The inner query finds the maximum salary, 80,000.
- The outer query excludes salaries equal to 80,000.
- `MAX()` returns the largest remaining distinct salary.

**Question 19. What is the difference between INNER JOIN and LEFT JOIN?**

Answer:

- INNER JOIN returns matching rows from both tables.
- LEFT JOIN returns all rows from the left table and matching rows from the right table. Unmatched right-side columns contain `NULL`.

Example:

```
SELECT
    e.name,
    d.department_name
FROM Employees e
LEFT JOIN Departments d
    ON e.department_id = d.department_id;
```

Employees without a matching department still appear in the result.

### **Transactions and indexing**

**Question 20. Explain ACID properties.**

Answer:

| Property    | Meaning                                                                        |
| ----------- | ------------------------------------------------------------------------------ |
| Atomicity   | All transaction operations succeed or the transaction rolls back               |
| Consistency | A transaction preserves defined database constraints                           |
| Isolation   | Concurrent transactions behave according to the selected isolation level       |
| Durability  | Committed changes survive failures within the database's durability guarantees |

Example: A bank transfer must debit one account and credit another as one logical transaction.

**Question 21. What is a dirty read?**

Answer:

A dirty read occurs when one transaction reads data written by another transaction that has not committed.

Example:

1. Transaction A changes a balance to ₹5,000.
2. Transaction B reads ₹5,000.
3. Transaction A rolls back.
4. Transaction B has read a value that was never committed.

Isolation levels control whether this behavior is permitted.

**Question 22. Why do databases use indexes?**

Answer:

Indexes help locate rows without scanning the entire table.

A B-tree or B+ tree index supports efficient searching, range queries, and ordered retrieval.

However, indexes:

- Consume storage.
- Add overhead to INSERT, UPDATE, and DELETE.
- Need maintenance.

An index is useful when its read-performance benefits justify its storage and write costs.

**Question 23. What is the difference between clustered and non-clustered indexes?**

Answer:

A clustered organization determines how table rows are organized around an index key.

A non-clustered index stores index entries separately from the table's row storage and provides a way to locate those rows.

Implementation differs across database engines.

For example, InnoDB organizes table data around its primary-key index. PostgreSQL's `CLUSTER` operation physically reorders a table, but does not continuously maintain that ordering.

## **Section C: DBMS scenario questions**

**Question 24. A query that previously took 100 ms now takes 8 seconds. How would you investigate?**

Answer:

Use a systematic approach:

1. Run `EXPLAIN` or the database's execution-plan tool.
2. Check whether indexes are being used.
3. Look for full table scans.
4. Inspect join strategies.
5. Check row estimates and database statistics.
6. Look for locks and blocking transactions.
7. Check whether data volume increased.
8. Inspect network latency and connection-pool saturation.
9. Compare the query plan with an earlier healthy plan.

Do not add indexes blindly. First identify the actual bottleneck.

**Question 25. Two users try to book the final available seat at the same time. How do you prevent double booking?**

Answer:

Use a database transaction with an atomic conditional update.

```
UPDATE Flights
SET available_seats = available_seats - 1
WHERE flight_id = 101
  AND available_seats > 0;
```

Then check the affected row count.

- One affected row means the seat was reserved.
- Zero affected rows means no seat was available or the flight was not found.

The update must run within the appropriate transaction and booking workflow. Use a unique reservation identifier and idempotency protection to prevent duplicate booking requests.

This approach avoids the unsafe pattern of reading the seat count first and updating it later without concurrency control.

## **Section C: Computer Networks**

### **Network fundamentals**

**Question 26. Explain the OSI model and its seven layers.**

Answer:

The OSI model divides network communication into seven layers.

| Layer | Name         | Main responsibility                          |
| ----- | ------------ | -------------------------------------------- |
| 7     | Application  | Network services for applications            |
| 6     | Presentation | Data representation, encryption, compression |
| 5     | Session      | Session management                           |
| 4     | Transport    | End-to-end communication                     |
| 3     | Network      | Logical addressing and routing               |
| 2     | Data Link    | Frames and MAC addressing                    |
| 1     | Physical     | Transmission of bits                         |

Example: When you open a website, HTTP operates at the application layer, TCP or QUIC provides transport functionality, IP handles network addressing, and Ethernet or Wi-Fi handles local network transmission.

**Question 27. What is the difference between TCP and UDP?**

Answer:

| TCP                                      | UDP                                        |
| ---------------------------------------- | ------------------------------------------ |
| Connection-oriented                      | Connectionless                             |
| Reliable, ordered byte stream            | No built-in delivery or ordering guarantee |
| Uses acknowledgements and retransmission | No built-in retransmission                 |
| Flow and congestion control              | No built-in transport-level flow control   |
| More protocol overhead                   | Smaller header                             |

TCP is commonly used for reliable data transfer.

UDP is used by applications such as DNS and real-time communication. QUIC also uses UDP as its transport substrate while implementing reliability and congestion control itself.

**Question 28. Explain the TCP three-way handshake.**

Answer:

The TCP handshake establishes a connection.

```
Client                    Server
  |                          |
  |-------- SYN -----------> |
  |                          |
  |<----- SYN + ACK -------- |
  |                          |
  |-------- ACK -----------> |
  |                          |
  |     Connection ready     |
```

- SYN: Client requests a connection.
- SYN-ACK: Server acknowledges and sends its own synchronization request.
- ACK: Client acknowledges the server.

After this exchange, the connection is established.

**Question 29. What happens when you type a URL into a browser?**

Answer:

A simplified sequence:

1. Browser checks applicable caches and stored state.
2. DNS resolution obtains an IP address if needed.
3. Browser establishes a transport connection, using TCP or QUIC depending on the protocol.
4. TLS secures the connection when HTTPS is used.
5. Browser sends an HTTP request.
6. Server processes the request.
7. Server returns an HTTP response.
8. Browser parses HTML and builds the DOM.
9. Browser processes CSS and builds the CSSOM.
10. Browser calculates layout, paints, and composites the page.
11. JavaScript executes and the page becomes interactive as required.

Some steps overlap or differ based on caching, connection reuse, HTTP version, and browser implementation.

### **IP addressing and subnetting**

**Question 30. What is the difference between an IP address and a MAC address?**

Answer:

- IP address is a logical network-layer address used for routing between networks.
- MAC address is a link-layer address used for communication within a local network segment.

A router forwards packets using IP addresses. A switch commonly forwards Ethernet frames using MAC addresses.

**Question 31. Calculate the usable host addresses for an IPv4&#x20;**`/26`**&#x20;network.**

Answer:

IPv4 has 32 bits.

Host bits:

32-26=6

Total addresses:

2^6=64

For an ordinary subnet:

64-2= 62 usable hosts

The two reserved addresses are the network address and broadcast address.

**Question 32. What is the network address and broadcast address for&#x20;**`192.168.1.70/26`**?**

Answer:

A `/26` subnet has 64 addresses per block.

The subnet ranges are:

- 192.168.1.0 to 192.168.1.63
- 192.168.1.64 to 192.168.1.127
- 192.168.1.128 to 192.168.1.191
- 192.168.1.192 to 192.168.1.255

The address `192.168.1.70` belongs to the second range.

Answer

- Network address: `192.168.1.64`
- Broadcast address: `192.168.1.127`
- Usable range: `192.168.1.65` to `192.168.1.126`

**Question 33. What is the purpose of DNS?**

Answer:

DNS translates domain names into information such as IP addresses.

For example:

```
www.example.com
       |
       v
      DNS
       |
       v
93.184.216.34
```

DNS supports different record types:

- A: IPv4 address.
- AAAA: IPv6 address.
- CNAME: Canonical name.
- MX: Mail exchange.
- NS: Name server.
- TXT: Text information.

DNS responses are commonly cached according to TTL values.

### **Routing and network security**

**Question 34. What does a router do?**

Answer:

A router forwards packets between networks using destination IP addresses and its routing table.

When multiple routes match, routers generally use longest-prefix matching to select the most specific route.

**Question 35. What is the difference between a switch and a router?**

Answer:

- A switch commonly forwards frames within a local network using MAC addresses.
- A router forwards packets between networks using IP addresses.

A Layer 3 switch also performs routing functions.

**Question 36. What is NAT?**

Answer:

Network Address Translation modifies IP addressing information as traffic passes through a network device.

PAT, commonly called NAT overload, allows multiple private devices to share one public IPv4 address by using different transport-layer port mappings.

Example:

```
Private device 1: 192.168.1.10:5000
Private device 2: 192.168.1.11:5000
                 |
                 v
             NAT Router
                 |
                 v
Public IP: 203.0.113.5
Different mapped ports
```

**Question 37. Explain HTTPS and TLS.**

Answer:

HTTPS is HTTP communication protected by TLS.

TLS provides:

- Encryption.
- Integrity protection.
- Server authentication through certificates.
- Optional client authentication.

A simplified TLS 1.3 handshake:

1. Client sends supported cryptographic parameters and key-share information.
2. Server responds with its selected parameters, key share, and certificate.
3. Client validates the server certificate.
4. Both sides derive shared session keys.
5. Encrypted application data is exchanged.

**Question 38. What is the difference between a firewall and an IDS?**

Answer:

- A firewall controls network traffic according to configured rules.
- An Intrusion Detection System (IDS) monitors activity and identifies suspicious behavior.
- An Intrusion Prevention System (IPS) can actively block detected malicious traffic.

### **Network troubleshooting**

**Question 39. A website is unavailable. How would you troubleshoot it?**

Answer:

Follow a layered approach.

1. Check whether the device has network connectivity.
2. Verify IP address and default gateway.
3. Test connectivity to the gateway.
4. Test connectivity to a known external IP.
5. Check DNS resolution with `nslookup`.
6. Check HTTP connectivity using `curl`.
7. Inspect proxy, firewall, and VPN settings.
8. Use `tracert` or `traceroute` to investigate the path.
9. Inspect packet captures when necessary.

Examples:

```
ipconfig /all
ping 192.168.1.1
nslookup example.com
tracert example.com
curl -I https://example.com
```

A failed ping alone does not prove a website is unavailable. ICMP traffic might be blocked.

## **Section D: Computer Organization and Architecture**

### **Number systems and binary arithmetic**

**Question 40. Convert decimal 45 into binary.**

Answer:

Divide repeatedly by 2.

| Division | Remainder |
| -------- | --------- |
| 45 / 2   | 1         |
| 22 / 2   | 0         |
| 11 / 2   | 1         |
| 5 / 2    | 1         |
| 2 / 2    | 0         |
| 1 / 2    | 1         |

Read remainders from bottom to top.

45_{10}= 101101_2

**Question 41. Calculate&#x20;**`1011 + 0110`**&#x20;in binary.**

Answer:

```
   1011
 + 0110
 -------
  10001
```

Decimal verification:

11+6=17

And:

17_{10}=10001_2

**Question 42. What is two's complement?**

Answer:

Two's complement is the common representation of signed integers in computer systems.

To obtain the negative representation:

1. Invert all bits.
2. Add 1.

Example: Represent `-5` using 8 bits.

Positive 5:

```
00000101
```

Invert:

```
11111010
```

Add 1:

```
11111011
```

Therefore:

-5= 11111011

**Question 43. What is integer overflow?**

Answer:

Integer overflow occurs when an arithmetic result exceeds the range representable by the chosen integer format.

For an 8-bit signed two's-complement integer:

-128  to 127

Adding 100 and 50 produces 150, which exceeds the maximum.

The stored result depends on the language and integer type. In JavaScript, ordinary `Number` arithmetic uses floating-point representation rather than a fixed-width signed integer type.

### **CPU architecture**

**Question 44. Explain the fetch-decode-execute cycle.**

Answer:

The CPU repeatedly performs three main stages:

1. Fetch: Read the next instruction from memory.
2. Decode: Determine the operation and operands.
3. Execute: Perform the operation.

```
       Fetch
         |
         v
       Decode
         |
         v
       Execute
         |
         v
     Next instruction
```

The program counter identifies the next instruction address.

**Question 45. What are the main components of a CPU?**

Answer:

- ALU: Performs arithmetic and logical operations.
- Control Unit: Coordinates instruction execution.
- Registers: Hold small amounts of fast working data.
- Cache: Stores frequently accessed data and instructions close to the CPU.

**Question 46. What is the difference between RAM and cache memory?**

Answer:

| RAM                        | Cache                                       |
| -------------------------- | ------------------------------------------- |
| Main working memory        | Small, faster memory close to CPU cores     |
| Larger capacity            | Smaller capacity                            |
| Usually DRAM               | Usually SRAM                                |
| Stores active program data | Stores recently or frequently accessed data |

### **Cache and performance**

**Question 47. Calculate average memory access time.**

Given:

- Cache access time = 2 ns.
- Main memory access time = 100 ns.
- Cache hit ratio = 90%.

Use:

AMAT = HitTime + MissRate * MissPenalty

Assuming 100 ns is the additional miss penalty:

AMAT=2+0.10 * 100

12 ns

If 100 ns instead represents the total main-memory access time measured from the start of the request, use:

AMAT=0.9(2)+0.1(102)=12 ns

The distinction between miss penalty and total miss access time matters when solving cache problems.

**Question 48. What is a cache hit and cache miss?**

Answer:

- Cache hit: Requested data is found in cache.
- Cache miss: Requested data is not found, so the system retrieves it from a lower memory level.

**Question 49. What is locality of reference?**

Answer:

Locality describes common memory-access patterns.

- Temporal locality: Recently accessed data is likely to be accessed again.
- Spatial locality: Nearby memory locations are likely to be accessed soon.

Caches exploit both.

### **Pipelining and performance**

**Question 50. What is CPU pipelining?**

Answer:

Pipelining divides instruction execution into stages so different instructions can occupy different stages simultaneously.

A common five-stage model:

```
IF -> ID -> EX -> MEM -> WB
```

- IF: Instruction Fetch.
- ID: Instruction Decode.
- EX: Execute.
- MEM: Memory Access.
- WB: Write Back.

Pipelining improves instruction throughput. It does not necessarily reduce the latency of an individual instruction.

**Question 51. What are pipeline hazards?**

Answer:

| Hazard     | Meaning                                             |
| ---------- | --------------------------------------------------- |
| Structural | Hardware resource conflict                          |
| Data       | Instruction depends on another instruction's result |
| Control    | Branch changes the instruction flow                 |

Techniques such as forwarding, stalls, and branch prediction help manage these hazards.

**Question 52. A CPU executes 1 billion instructions at a CPI of 2 and clock rate of 2 GHz. Calculate execution time.**

Answer:

CPU Time = Instruction Count * CPI / Clock Rate

= (10^9 * 2)/(2 * 10^9)

1 second

## **Section E: Object-Oriented Programming**

### **OOP principles**

**Question 53. What are the four pillars of OOP?**

Answer:

- Encapsulation: Bundling data and methods while controlling access.
- Abstraction: Exposing essential behavior and hiding implementation details.
- Inheritance: Creating a class based on another class.
- Polymorphism: Using a common interface with different implementations.

**Question 54. What is the difference between abstraction and encapsulation?**

Answer:

Abstraction focuses on what an object does.

Encapsulation focuses on protecting how its internal state is managed.

Example:

A bank account exposes `withdraw()` but keeps its balance private.

The exposed operation demonstrates abstraction. Private balance and controlled modification demonstrate encapsulation.

**Question 55. What is the Liskov Substitution Principle?**

Answer:

Objects of a subtype should be usable wherever objects of the parent type are expected without breaking the program's correctness.

A child class should honor the behavioral expectations of its parent.

### **Polymorphism and inheritance**

**Question 56. What is method overriding?**

Answer:

Method overriding happens when a subclass provides a new implementation of an inherited method.

```
class Animal {
  speak(): void {
    console.log("Animal sound");
  }
}

class Dog extends Animal {
  override speak(): void {
    console.log("Bark");
  }
}

new Dog().speak();
```

Output:

```
Bark
```

**Question 57. What is composition over inheritance?**

Answer:

Composition builds behavior by combining objects that provide specific capabilities.

Inheritance creates a parent-child relationship.

Composition is often preferred when behavior needs to be changed or combined independently.

### **SOLID and design principles**

**Question 58. What does the Single Responsibility Principle mean?**

Answer:

A class should have one cohesive responsibility and one primary reason to change.

For example, a class that validates employees, stores them, and sends emails has too many responsibilities.

Separate those operations into appropriate collaborators.

**Question 59. What is Dependency Inversion?**

Answer:

High-level modules should not depend directly on low-level implementation details. Both should depend on abstractions.

Example:

An employee service depends on a repository interface rather than directly depending on a particular database implementation.

**Question 60. What is the difference between Dependency Injection and Dependency Inversion?**

Answer:

- Dependency Inversion is a design principle.
- Dependency Injection is a technique for providing an object with its dependencies.

Constructor injection example:

```
interface EmployeeRepository {
  save(name: string): void;
}

class EmployeeService {
  constructor(
    private repository: EmployeeRepository
  ) {}

  create(name: string): void {
    this.repository.save(name);
  }
}
```

The dependency is provided from outside.

### **Design patterns and object design**

**Question 61. When would you use the Strategy pattern?**

Answer:

Use Strategy when multiple interchangeable algorithms or behaviors exist.

Example: Different payment methods can implement a common payment interface.

```
interface PaymentStrategy {
  pay(amount: number): void;
}

class CardPayment implements PaymentStrategy {
  pay(amount: number): void {
    console.log(`Paid ${amount} by card`);
  }
}

class UpiPayment implements PaymentStrategy {
  pay(amount: number): void {
    console.log(`Paid ${amount} by UPI`);
  }
}
```

The payment method can change without rewriting the checkout workflow.

**Question 62. What is the difference between aggregation and composition?**

Answer:

- Aggregation represents a weak whole-part relationship. Parts have independent lifecycles.
- Composition represents stronger ownership. Parts are managed as components of the whole.

These are design relationships, not special runtime-enforced TypeScript features.

**Question 63. What is object identity?**

Answer:

Object identity distinguishes one object instance from another.

```
const a = { id: 1 };
const b = { id: 1 };

console.log(a === b);
```

Output:

```
false
```

They have equal-looking properties but different identities.

**Question 64. What is an invariant in OOP?**

Answer:

An invariant is a condition that must remain true throughout an object's valid lifetime.

For a bank account, an invariant might be that the balance never becomes negative.

The class enforces it through controlled state changes and validation.


### **Section F: Compiler and Runtime Fundamentals**

**65. What is the difference between a compiler and an interpreter?**

Answer:

- A compiler translates source code into another form before execution.
- An interpreter executes instructions through a runtime environment.
- Modern language runtimes often combine compilation and interpretation.

Example:

- C is commonly compiled into machine code before execution.
- JavaScript engines such as V8 interpret and compile code using JIT techniques.

**66. What is the difference between AOT and JIT compilation?**

Answer:

| AOT                                 | JIT                                   |
| ----------------------------------- | ------------------------------------- |
| Ahead-of-time compilation           | Just-in-time compilation              |
| Happens before execution            | Happens during execution              |
| Produces compiled output in advance | Compiles code while the program runs  |
| Can reduce startup compilation work | Can optimize frequently executed code |

Example: A C program is commonly compiled ahead of time. V8 uses JIT compilation to optimize JavaScript during execution.

**67. Explain the difference between source code, bytecode, and machine code.**

Answer:

- Source code: Human-readable instructions written by a programmer.
- Bytecode: Intermediate instructions executed by a virtual machine or runtime.
- Machine code: Processor-specific instructions executed directly by the CPU.

Example:

Java source code → Java bytecode → JVM execution.

JavaScript source code → V8 parsing and compilation → machine code for optimized execution.

JavaScript does not require a universal bytecode format.

**68. What are a lexer, parser, and Abstract Syntax Tree?**

Answer:

They are stages in understanding source code.

- Lexer: Converts characters into tokens.
- Parser: Checks the token sequence against language grammar.
- AST: Represents the program as a structured tree.

Example:

```
const total = price + 10;
```

The lexer identifies tokens such as `const`, `total`, `=`, `price`, `+`, and `10`.

The parser builds a structure representing a variable declaration and addition expression.

The AST allows later stages to analyze and transform the program.

**69. What are compilation, linking, and loading?**

Answer:

- Compilation translates source code into object code or another intermediate representation.
- Linking combines compiled units and resolves external references.
- Loading places the executable and required components into memory so execution can begin.

Example:

A C application with multiple source files is compiled into object files. The linker combines them into an executable. The operating system loads it into memory.

**70. What happens when a JavaScript function is called?**

Answer:

The JavaScript engine creates a function execution context.

The call stack tracks active function calls.

Example:

```
function first() {
  second();
}

function second() {
  console.log("Hello");
}

first();
```

Execution flow:

```
Global execution context
        |
        v
first() added to stack
        |
        v
second() added to stack
        |
        v
console.log() executes
        |
        v
second() removed
        |
        v
first() removed
```

The stack manages function execution. Objects and other dynamically allocated data are generally stored in the heap.

**71. What is the Temporal Dead Zone, and how does it differ from&#x20;**`var`**&#x20;hoisting?**

Answer:

`var` declarations are initialized with `undefined` when their scope is created.

`let` and `const` declarations are also registered during scope creation, but remain uninitialized until execution reaches their declarations.

```
console.log(a); // undefined
var a = 10;

console.log(b); // ReferenceError
let b = 20;
```

The period before the `let` or `const` declaration is initialized is called the Temporal Dead Zone.

**72. Can circular references cause memory leaks in JavaScript?**

Answer:

A circular reference alone does not necessarily cause a memory leak.

```
let first = {};
let second = {};

first.other = second;
second.other = first;

first = null;
second = null;
```

If neither object is reachable from a garbage collection root, the garbage collector can reclaim both objects.

A memory leak occurs when objects remain reachable even though the application no longer needs them.

Common causes include:

- Unremoved event listeners.
- Uncontrolled timers.
- Unbounded caches.
- Unintentionally retained references.

### **Section G: Distributed Computing**

**73. What is the difference between REST, RPC, and message queues?**

Answer:

| Approach      | Purpose                                | Example                |
| ------------- | -------------------------------------- | ---------------------- |
| REST          | Resource-based communication over HTTP | `GET /users/10`        |
| RPC           | Calls a remote operation               | `calculateSalary(10)`  |
| Message queue | Asynchronous message exchange          | Order processing queue |

REST and RPC often involve request-response communication.

Message queues allow a producer to send work without waiting for a consumer to finish it.

**74. A service sends requests to three other services sequentially. Each takes 200 ms. What is the total response time? What if the calls run in parallel?**

Answer:

Sequential:

200 + 200 + 200 = 600 ms

Parallel:

max(200,200,200)=200 ms

The parallel approach reduces waiting time, assuming the calls are independent and the system has enough resources.

**75. A payment request times out. The client retries, but the original payment succeeded. What problem can occur?**

Answer:

The customer might be charged twice.

This is a duplicate operation problem.

Solution: Use an idempotency key.

Example:

```
POST /payments
Idempotency-Key: order-123-payment
```

The server records the key and result. If the same request arrives again, it returns the existing result instead of creating another payment.

**76. What is replication lag?**

Answer:

Replication lag is the delay between a database write on the primary and its availability on a replica.

Example:

1. A user updates their profile.
2. The primary database stores the update.
3. The application immediately reads from a replica.
4. The replica has not received the update yet.
5. The user sees the old profile.

This is called a stale read.

Possible solutions include reading from the primary after a write or using a consistency mechanism that guarantees read-after-write behavior.

**77. What is the difference between replication and sharding?**

Answer:

| Replication                                         | Sharding                                 |
| --------------------------------------------------- | ---------------------------------------- |
| Copies data across multiple servers                 | Splits data across multiple servers      |
| Improves availability and read capacity             | Distributes storage and workload         |
| Each replica holds a copy of the replicated dataset | Each shard holds a subset of the dataset |

Example:

- Replication: Three database servers hold copies of customer records.
- Sharding: Customers with IDs 1–1000 go to one shard, and IDs 1001–2000 go to another.

**78. Explain the CAP theorem.**

Answer:

CAP describes three properties of distributed data systems:

- Consistency: Reads return the latest successful write, according to the system's consistency guarantee.
- Availability: Every request to a non-failed node receives a response.
- Partition tolerance: The system continues operating despite communication failures between nodes.

When a network partition occurs, a distributed system must make a trade-off between consistency and availability for affected operations.

It is misleading to say a system simply chooses two properties permanently. The trade-off becomes important during a partition.

**79. What does a circuit breaker do?**

Answer:

A circuit breaker prevents repeated requests to a failing service.

It has three common states:

- Closed: Requests flow normally.
- Open: Requests are rejected or failed quickly.
- Half-open: A limited number of test requests check whether the service has recovered.

Example:

If a payment service keeps timing out, the order service temporarily stops calling it. This prevents unnecessary load and allows recovery.

**80. An order service calls a payment service. The payment succeeds, but the order service crashes before recording the result. What should the system do?**

Answer:

It must avoid charging the customer again when recovering.

A robust approach:

1. Assign a unique payment or transaction ID.
2. Store the payment operation's status.
3. Use an idempotency key when calling the payment service.
4. On recovery, check the payment status using the transaction ID.
5. Update the order based on the confirmed payment result.

This is a distributed consistency problem. A local database transaction alone cannot make two independent services atomic.

### **Section H: Integrated CS Scenarios**

**81. A user reports that a website is slow. How would you investigate it?**

Answer:

Investigate from the client to the database.

| Layer    | What to investigate                               |
| -------- | ------------------------------------------------- |
| Browser  | JavaScript execution, rendering, large assets     |
| DNS      | DNS resolution delay                              |
| Network  | Latency, packet loss, connection setup            |
| TLS/HTTP | Handshake time, response headers, payload size    |
| Backend  | CPU, memory, thread or connection pool saturation |
| Database | Slow queries, missing indexes, locks              |

Use browser developer tools, network traces, application logs, metrics, and database query plans.

Do not assume the database is responsible before measuring each layer.

**82. A user clicks a purchase button twice. Two orders are created. How would you prevent this?**

Answer:

Use multiple protections:

- Disable the button while the first request is being processed.
- Generate a unique idempotency key for the purchase.
- Enforce a unique constraint on the order or request identifier in the database.
- Use a transaction to protect related database changes.

The frontend prevents accidental repeated clicks. The backend and database enforce correctness.

**83. A Node.js application has high memory usage. What would you investigate?**

Answer:

Check:

- Heap usage over time.
- Objects retained by long-lived references.
- Event listeners that are not removed.
- Timers that continue running.
- Unbounded caches.
- Large closures retaining unnecessary data.

Use heap snapshots and memory profiling to compare retained objects.

High memory usage alone does not prove a memory leak. Confirm whether memory continues growing after normal workloads and garbage collection.

**84. A read-heavy application needs to support millions of users. What design choices would help?**

Answer:

A possible architecture:

```
Users
  |
Load Balancer
  |
Application Servers
  |
Cache Layer
  |
Database Read Replicas
  |
Primary Database
```

Useful techniques:

- Horizontal scaling of application servers.
- Caching frequently requested data.
- Database read replicas.
- Proper indexing.
- Pagination.
- Sharding when a single database cannot handle the workload.
- Monitoring and load testing.

Each choice introduces trade-offs. For example, caching and replicas can return stale data.

**85. Explain how TypeScript code reaches the browser.**

Answer:

A typical frontend build process:

```
TypeScript source
       |
       v
Type checking and transpilation
       |
       v
JavaScript output
       |
       v
Bundling and optimization
       |
       v
Browser downloads JavaScript
       |
       v
JavaScript engine parses and executes it
```

TypeScript types are removed during transpilation. Browsers execute JavaScript, not TypeScript types.

The JavaScript engine then performs its own parsing, compilation, optimization, and execution.

**86. A distributed application loses communication between two data centers. What problems might occur?**

Answer:

Possible problems:

- Requests time out.
- Replicas become inconsistent.
- Some services become unavailable.
- Retried operations create duplicates if they are not idempotent.
- Different nodes might temporarily hold different data.

The system needs clear failure-handling rules, timeouts, retries with backoff, idempotency, monitoring, and an appropriate consistency strategy.

For critical operations such as payments, correctness must take priority over blindly retrying requests.
