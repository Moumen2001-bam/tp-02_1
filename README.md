# tp-02_1
code 02

#include <stdio.h>

int StringLength(char *str) {
    int len = 0;
    while (str[len] != '\0' && str[len] != '\n') len++;
    return len;
}

int main() {
    char s[100];
    printf("Enter a string: ");
    fgets(s, 100, stdin);
    printf("Length = %d\n", StringLength(s));
    return 0;
}
