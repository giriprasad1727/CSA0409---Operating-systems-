#include <stdio.h>
#include <time.h>

int a[1000][1000];

int main() {
    int i, j;
    clock_t s, e;

    s = clock();
    for(i=0;i<1000;i++)
        for(j=0;j<1000;j++)
            a[i][j] = 1;
    e = clock();

    printf("Row time: %f\n",
           (double)(e-s)/CLOCKS_PER_SEC);

    s = clock();
    for(j=0;j<1000;j++)
        for(i=0;i<1000;i++)
            a[i][j] = 2;
    e = clock();

    printf("Column time: %f\n",
           (double)(e-s)/CLOCKS_PER_SEC);

    return 0;
}
