#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main() {
    int pid=fork();

    if(pid==0) {
        printf("Child Process\n");
        fflush(stdout);
        execlp("echo","echo","Execution Success",NULL);
        _exit(1);
    }
    else if(pid>0) {
        wait(NULL);
        printf("Parent Process\n");
    }

    return 0;
}
