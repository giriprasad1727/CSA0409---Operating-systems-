#include <stdio.h>

int main() {
    int b[4]={6,2,8,3}, p[4]={1,2,3,4};
    int i,j,t,w=0;

    printf("FCFS Waiting Times: ");
    for(i=0;i<4;i++) {
        printf("%d ",w);
        w+=b[i];
    }

    for(i=0;i<4;i++)
        for(j=i+1;j<4;j++)
            if(b[i]>b[j]) {
                t=b[i]; b[i]=b[j]; b[j]=t;
                t=p[i]; p[i]=p[j]; p[j]=t;
            }

    printf("\nSJF Order: ");
    for(i=0;i<4;i++)
        printf("P%d ",p[i]);

    return 0;
}
