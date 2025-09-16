# program-16
#include <stdio.h>

int main() {
    int a, b, c;
    printf("Enter the first intege : ");
    scanf("%d", &a);
    printf("Enter the second  intege : ");
    scanf("%d",&b);
     printf("Enter the third intege : ");
    scanf("%d",&c);
    if (a >= b && a >= c)
    {
        printf("Largest is %d\n", a);
    }
    else if (b >= a && b >= c)
    {
        printf("Largest is %d\n", b);
    }
    else
    {
        printf("Largest is %d\n", c);
    }
    return 0;
}
