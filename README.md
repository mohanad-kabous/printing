# printing
this repo about printing names as my first program i did in c code

#include <stdio.h>

int main() {
    char name[50];

    printf("Enter your name: ");
    scanf("%s", name);   // user types a name

    printf("You entered: %s\n", name);

    return 0;
}
