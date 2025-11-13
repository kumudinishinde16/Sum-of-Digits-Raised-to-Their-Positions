# Sum-of-Digits-Raised-to-Their-Positions
#include <stdio.h>
#include <math.h>

int digitalPowerSum(int n, int pos) {
    if (n == 0)
        return 0;
    int digit = n % 10;
    return pow(digit, pos) + digitalPowerSum(n / 10, pos + 1);
}

int main() {
    int num;
    printf("Enter a number: ");
    scanf("%d", &num);

    int result = digitalPowerSum(num, 1);
    printf("Digital Power Sum = %d\n", result);

    return 0;
}
