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
