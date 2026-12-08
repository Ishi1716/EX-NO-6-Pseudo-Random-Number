# EX-NO-6-Pseudo-Random-Number

# AIM: 
Implementation of Pseudorandom Number Generation Using Standard library

# ALGORITHM:
Start the program and import the required libraries.
Seed the random number generator using the current time(i.e) rand(time(0));
Get the number of randon number to generate.
Pass the value for number of iterations and print the numbers.
End the program.

# PROGRAM:
```
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
int main() {
int n, i;
srand(time(0));
printf("Enter number of random numbers: ");
scanf("%d", &n);
for (i = 0; i < n; i++)
 printf("%d ", rand());
return 0;
}
```
# OUTPUT:

<img width="868" height="342" alt="Screenshot 2026-12-08 110539" src="https://github.com/user-attachments/assets/80f3ccfe-b307-4dd3-9122-b81c1b154b61" />

# RESULT:

The program is executed successfully

