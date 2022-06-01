### Write or read file
```
#include<stdio.h>
#include<stdlib.h>

void write_file(FILE *f)
{
    char c;
    f = fopen("w_r.txt", "w");
    if(f == NULL)
    {
        printf("File not created.");
        exit(0);
    }
    printf("Enter the data : \n");
    while((c=getchar()) != EOF)
        fputc(c, f);
    fclose(f);
}

void read_file(FILE *f)
{
    char c;
    f = fopen("w_r.txt", "r");
    while((c=fgetc(f)) != EOF)
        putchar(c);
    fclose(f);
}

void main()
{
    FILE *fptr;
    write_file(fptr);
    read_file(fptr);
}
```
### Sum of n numbers:
```
#include<stdio.h>
#include<stdlib.h>

int add(int n);

void main()
{
    int n, sum;
    printf("Enter the value of n : ");
    scanf("%d", &n);
    FILE *fptr;
    fptr = fopen("data.txt", "w");
    if(fptr == NULL)
    {
        printf("File is not created.");
        exit(0);
    }
    sum = add(n);
    fprintf(fptr, "%d", sum);
    fclose(fptr);
    printf("File has been successfully written.");
}

int add(int n)
{
    int sum;
    sum = (n*(n+1))/2;
    return sum;
}
```