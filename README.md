[EXP-1-FILE-HANDLING-FUNCTIONS.md](https://github.com/user-attachments/files/37057082/EXP-1-FILE-HANDLING-FUNCTIONS.md)
# EXPERIMENT 1: FILE HANDLING FUNCTIONS
### NAME: SHANMUGAVEL RM
### REGISTER NUMBER: 212222230142

## AIM
To demonstrate file handling functions in C by writing, appending and reading text from a file.

## SOFTWARE REQUIRED
- Programming Language: C
- Compiler: GCC
- IDE: Visual Studio Code / Code::Blocks

## PROCEDURE
1. Declare a file pointer and a character variable of type int.
2. Open sample.txt in write mode, write text using fprintf(), and close it.
3. Open the file in append mode and add text using fputs() and fputc().
4. Reopen in read mode and read characters using fgetc() until EOF.
5. Close the file and terminate the program.

## PROGRAM

```c
#include <stdio.h>

int main(void)
{
    FILE *fp;
    int ch;

    fp = fopen("sample.txt", "w");
    if (fp == NULL) {
        perror("Unable to open file");
        return 1;
    }
    fprintf(fp, "Welcome to Advanced C Programming.\n");
    fclose(fp);

    fp = fopen("sample.txt", "a");
    if (fp == NULL) {
        perror("Unable to open file");
        return 1;
    }
    fputs("File Handling Functions in C.", fp);
    fputc('\n', fp);
    fclose(fp);

    fp = fopen("sample.txt", "r");
    if (fp == NULL) {
        perror("Unable to open file");
        return 1;
    }
    printf("Contents of the file:\n");
    while ((ch = fgetc(fp)) != EOF)
        putchar(ch);
    fclose(fp);
    return 0;
}
```

## OUTPUT

```text
Contents of the file:
Welcome to Advanced C Programming.
File Handling Functions in C.
```

![Experiment 1 output](images/exp1-output.png)

## RESULT
Thus, the C program for file handling functions was successfully compiled and executed.
