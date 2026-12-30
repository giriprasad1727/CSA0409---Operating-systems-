#include <stdio.h>

int main() {
    int b[3]={5,3,4}, r[3]={5,3,4};
    int i, q=2, left=1;

    printf("Round Robin:\n");

    while(left) {
        left=0;
        for(i=0;i<3;i++) {
            if(r[i]>0) {
                printf("P%d ",i+1);
                r[i]-=(r[i]>q?q:r[i]);
            }
            if(r[i]>0) left=1;
        }
    }

    int p[3]={2,1,3};
    printf("\nPriority Order:\n");
    for(int j=1;j<=3;j++)
        for(i=0;i<3;i++)
            if(p[i]==j) printf("P%d ",i+1);

    return 0;
}
