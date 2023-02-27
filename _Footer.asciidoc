/////////Q1//////////

UNDERSTOOD Q1
/////////Q2//////////
#include <stdio.h>

int main() {
  int i;

  // for loop with if-else condition
  printf("For loop with if-else condition:\n");
  for (i = 0; i <= 10; i++) {
    if (i % 2 == 0) {
      printf("%d is even\n", i);
    } else {
      printf("%d is odd\n", i);
    }
  }

  // while loop with if-else condition
  printf("\nWhile loop with if-else condition:\n");
  i = 0;
  while (i <= 10) {
    if (i % 2 == 0) {
      printf("%d is even\n", i);
    } else {
      printf("%d is odd\n", i);
    }
    i++;
  }

  // do-while loop with if-else condition
  printf("\nDo-while loop with if-else condition:\n");
  i = 0;
  do {
    if (i % 2 == 0) {
      printf("%d is even\n", i);
    } else {
      printf("%d is odd\n", i);
    }
    i++;
  } while (i <= 10);

  return 0;
}

#include <stdio.h>

#include <limits.h>

#include <float.h>

int main() {
  // Integer variables
  int num1 = 10;
  short int num2 = 20;
  long int num3 = 30;
  unsigned int num4 = 40;
  unsigned short int num5 = 50;
  unsigned long int num6 = 60;
  signed int num7 = -10;
  signed short int num8 = -20;
  signed long int num9 = -30;

  // Floating-point variables
  float num10 = 3.14159;
  double num11 = 1.23456789;
  long double num12 = 2.71828182846;

  // Character variables
  char ch1 = 'A';
  unsigned char ch2 = 'B';
  signed char ch3 = 'C';

  // Simple keywords
  _Bool bool1 = 1;

  // Void variable
  void *ptr1;

  // Print all variables
  printf("Integer variables:\n");
  printf("num1 = %d\n", num1);
  printf("num2 = %hd\n", num2);
  printf("num3 = %ld\n", num3);
  printf("num4 = %u\n", num4);
  printf("num5 = %hu\n", num5);
  printf("num6 = %lu\n", num6);
  printf("num7 = %d\n", num7);
  printf("num8 = %hd\n", num8);
  printf("num9 = %ld\n", num9);

  printf("\nFloating-point variables:\n");
  printf("num10 = %f\n", num10);
  printf("num11 = %lf\n", num11);
  printf("num12 = %Lf\n", num12);

  printf("\nCharacter variables:\n");
  printf("ch1 = %c\n", ch1);
  printf("ch2 = %c\n", ch2);
  printf("ch3 = %c\n", ch3);

  printf("\nOther variables:\n");
  printf("bool1 = %d\n", bool1);
  printf("ptr1 = %p\n", ptr1);

return 0;
}

///////////Q3//////////////

#include <stdio.h>


int main() {
  int a = 5, b = 7;

  // Unary operators
  printf("Unary operators:\n");
  printf("a = %d\n", a);
  printf("b = %d\n", b);
  printf("++a = %d\n", ++a);
  printf("--b = %d\n", --b);

  // Binary operators
  printf("\nBinary operators:\n");
  printf("a + b = %d\n", a + b);
  printf("a - b = %d\n", a - b);
  printf("a * b = %d\n", a * b);
  printf("a / b = %d\n", a / b);
  printf("a %% b = %d\n", a % b);

  // Logical operators
  printf("\nLogical operators:\n");
  printf("a && b = %d\n", a && b);
  printf("a || b = %d\n", a || b);
  printf("!a = %d\n", !a);
  printf("!b = %d\n", !b);

  // Relational operators
  printf("\nRelational operators:\n");
  printf("a == b = %d\n", a == b);
  printf("a != b = %d\n", a != b);
  printf("a > b = %d\n", a > b);
  printf("a < b = %d\n", a < b);
  printf("a >= b = %d\n", a >= b);
  printf("a <= b = %d\n", a <= b);

  // Bitwise operators
  printf("\nBitwise operators:\n");
  printf("a & b = %d\n", a & b);
  printf("a | b = %d\n", a | b);
  printf("a ^ b = %d\n", a ^ b);
  printf("~a = %d\n", ~a);
  printf("~b = %d\n", ~b);
  printf("a << 2 = %d\n", a << 2);
  printf("b >> 2 = %d\n", b >> 2);

  // Conditional operator
  printf("\nConditional operator:\n");
  printf("a > b ? a : b = %d\n", a > b ? a : b);

  // If-else statement
  printf("\nIf-else statement:\n");
  if (a > b) {
    printf("a is greater than b\n");
  } else {
    printf("b is greater than a\n");
  }

  return 0;
}