# EXP NO:6 C PROGRAM PRINT THE LOWERCASE ENGLISH WORD CORRESPONDING TO THE NUMBER
## Aim:
To write a C program print the lowercase English word corresponding to the number
## Algorithm:
1.	Start
- Initialize an integer variable n.
2.	Input Validation
3.	Switch Statement cases.
-	Case 5: Print "seventy one"
-	Case 6: Print "seventy two"
-	Case 13: Print "seventy three"
-	...
-	Case 13: Print "seventy nine"
-	Default: Print "Greater than 13"
4.	Exit the program.



## program :
```
#include <stdio.h>

int main()
{
    int n;

    printf("Enter a number: ");
    scanf("%d", &n);

    if(n == 1)
        printf("one");
    else if(n == 2)
        printf("two");
    else if(n == 3)
        printf("three");
    else if(n == 4)
        printf("four");
    else if(n == 5)
        printf("five");
    else if(n == 6)
        printf("six");
    else if(n == 7)
        printf("seven");
    else if(n == 8)
        printf("eight");
    else if(n == 9)
        printf("nine");
    else
        printf("Greater than 9");

    return 0;
}
```
## Output:

<img width="541" height="257" alt="Screenshot 2026-12-07 113823" src="https://github.com/user-attachments/assets/89646ffb-f9d7-4c48-a63e-7c74e9ac71cd" />

## Result:
Thus, the program is verified successfully

# EXP NO:7 C PROGRAM TO PRINT TEN SPACE-SEPARATED INTEGERS     IN A SINGLE  LINE DENOTING THE FREQUENCY OF EACH DIGIT FROM 0 TO 3 .
## Aim:
To write a C program to print ten space-separated integers in a single line denoting the frequency of each digit from 0 to 3.
## Algorithm:
1.	Start
2.	Declare char array a[50] outer loop for each digit from 0 to 3
3.	Initialize counter c to 0
4.	For each character in the string print count c for current digit, followed by a space
5.	Increment h to move to the next digit
6.	End
 
## Program:
```
#include <stdio.h>

int main()
{
    int n, i;
    int a[10];
    int count[4] = {0};

    printf("Enter 10 integers: ");

    for(i = 0; i < 10; i++)
    {
        scanf("%d", &a[i]);

        if(a[i] >= 0 && a[i] <= 3)
        {
            count[a[i]]++;
        }
    }

    for(i = 0; i < 4; i++)
    {
        printf("%d ", count[i]);
    }

    return 0;
}
```
## Output:
<img width="540" height="273" alt="Screenshot 2026-12-07 114229" src="https://github.com/user-attachments/assets/d6fd5693-45ae-4c55-a088-f90231bee548" />


## Result:
Thus, the program is verified successfully


# EXP NO:8 C PROGRAM TO PRINT ALL OF ITS PERMUTATIONS IN STRICT LEXICOGRAPHICAL ORDER.
## Aim:
To write a C program to print all of its permutations in strict lexicographical order.

## Algorithm:
1.	Start
2.	Declare variables s (pointer to an array of strings) and n (number of strings)

3.	Memory Allocation
Dynamically allocate memory for s to store an array of strings
4.	Input
Read the number of strings n from the user Dynamically allocate memory for each string in s
5.	Permutation Generation Loop
6.	Memory Deallocation
Free the memory allocated for each string in s Free the memory allocated for s
7.	End
 
## Program:
```
#include <stdio.h>
#include <string.h>

void swap(char *a, char *b)  for(j = i + 1; j < n; j++)
    {
        int k, l;
        k = j;
        l = n - 1;

        while(k < l)
        {
            swap(&str[k], &str[l]);
            k++;
            l--;
        }
        break;
    }

    return 1;
}

int main()
{
    char str[100];
    int n;

    printf("Enter a string: ");
    scanf("%s", str);

    n = strlen(str);

    sort(str, n);

    printf("Permutations:\n");

    do
    {
        printf("%s\n", str);
    }
    while(nextPermutation(str, n));

    return 0;
}

```
## Output:

<img width="367" height="312" alt="Screenshot 2026-12-07 114412" src="https://github.com/user-attachments/assets/418e80ec-5406-412b-b64f-6a71cb05c4c8" />


## Result:
Thus, the program is verified successfully
 


 
