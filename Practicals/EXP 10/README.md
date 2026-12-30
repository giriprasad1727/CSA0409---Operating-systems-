#include <stdio.h>

int main() {
    int a[4]={0,2,4,5};
    int b[4]={3,4,2,1};
    int i, time=0;

    for(i=0;i<4;i++) {
        if(time<a[i]) time=a[i];
        time+=b[i];
        printf("Task %d completed at %d\n",
               i+1,time);
    }

    return 0;
}
