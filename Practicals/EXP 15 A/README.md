#include <stdio.h>
#include <sys/ipc.h>
#include <sys/shm.h>
#include <unistd.h>
#include <sys/wait.h>
#include <string.h>

int main() {
    int id=shmget(IPC_PRIVATE,1024,0666|IPC_CREAT);
    if(id<0) return 1;

    char *p=shmat(id,NULL,0);

    if(fork()==0) {
        strcpy(p,"Hello Shared Memory");
        _exit(0);
    }
    else {
        wait(NULL);
        printf("%s\n",p);
        shmdt(p);
        shmctl(id,IPC_RMID,NULL);
    }

    return 0;
}
