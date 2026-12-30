#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main() {
    int fd[2];
    char msg[50]={0};

    pipe(fd);

    if(fork()==0) {
        close(fd[0]);
        write(fd[1],"Hello Parent",12);
        close(fd[1]);
        _exit(0);
    }
    else {
        close(fd[1]);
        read(fd[0],msg,49);
        printf("Received: %s\n",msg);
        close(fd[0]);
        wait(NULL);
    }

    return 0;
}
