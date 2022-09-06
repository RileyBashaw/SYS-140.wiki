
Video Notes

Binary is represented by 1's and 0's, 1 is on, 0 is off.

Positional notation is adding additional digits from the Base 10.

Alphanumeric characters are used in URLs and URL Shorteners.



**Number Systems: Decimal, Binary, Octal and Hexadecimal - Medium.com Notes**

Base 10 (Decimal)
Base 2 (Binary)
Base 8 (Octal)
Base 16 (Hexadecimal) - Uses 10 digits and 6 Characters to show any number

0 is a very important number in these values, because it helps us understand the size of a number.

Add a digit to the left to make right 0 when you have used all symbols, then add 1 to the digit on the left to the last symbol.
When you utilize all symbols on both left and right, make both 0 and add 1 to the left.

Once you reach 9, make closest right digit 0, add 1 to the left to make the value 10. Continue to add further value (20,100, etc)

To read numbers, look at the symbol that represents the quantity (0 through 9) and the value of the digit based on it's spot in the number.

Example: 8 means 8, 24 is [4 is 4, 2 is 20], 564 is 6+(10*4)+(5*100)=546


Binary: 01 is 1, switch around it becomes 10. 0,1,10,11,100,101,110,111,1000 - Continue changing 0's to 1's, and add additional digits as you go on.

101 is the number 5 because 101 represents 5 changes from 01. 

Given this, there are 10 digits and 6 in Hexadecimal, so once you reach past 9, the next number represented becomes A, B, C, and so forth, all the way to F, and then it starts again at 10.


**Hexadecimal Notation - Medium.com**

1001101110011110110101 Binary to Hex: 10=2 0110=6 1110=E 0111=7 10011=B 0101=5

0x39A7F8 Hex to Binary: 3=0011 9=1001 A=1010 7=0111 F=1111 8=1000


**Signed and Unsigned Numbers - Medium.com**

111011 =  2^5 2^4 2^3 2^2 2^1 2^0

When 111011 is shown as a 32-bit computer word (0000 0000 0000 0000 0000 0000 0011 1011) The least significant bit is on the right, and the most significant is on the left. 

Unsigned coding is when every number has different encoding, so with w bits the number range is 0 to 2^w-1

Two's Completement Coding is used to represent negative values, so the most significant bit is negative. All negative numbers in this scenario have a 1 in the most significant bit (A sign bit, 1 is negative and 0 is positive). 

1011's value calculated =  (-1*2^3)+(0x2^2)+(1x2^1)+(1x2^0)=-8+0+2+1=-5   W bit number range = -2^w-1 to 2^w-1-(1)

To convert between 16 bit and 32 bit, just add more 0's, hence why it's called a **Zero Extension**!


Sign Extension is essentially inverse, converting 0's to 1's and vice versa. (0100 becomes 1011)












