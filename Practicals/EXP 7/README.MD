#include <stdio.h>
#include <unistd.h>
#include <time.h>

int main() {
    int i;
    clock_t s, e;

    s = clock();
    for(i=0;i<100000;i++)
        write(1, "A", 1);
    e = clock();

    fprintf(stderr, "\nWrite time: %f\n",
            (double)(e-s)/CLOCKS_PER_SEC);

    s = clock();
    for(i=0;i<100000;i++)
        fwrite("A", 1, 1, stdout);
    fflush(stdout);
    e = clock();

    fprintf(stderr, "\nFwrite time: %f\n",
            (double)(e-s)/CLOCKS_PER_SEC);

    return 0;
}
