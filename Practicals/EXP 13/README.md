#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main() {
    int pid=fork();

    if(pid==0) {
        printf("Child Process\n");
    }
    else if(pid>0) {
        sleep(2);
        printf("Parent Process\n");
        wait(NULL);
    }

    return 0;
}
