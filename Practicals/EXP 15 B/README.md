#include <stdio.h>
#include <sys/ipc.h>
#include <sys/msg.h>
#include <string.h>

struct message {
    long type;
    char text[50];
};

int main() {
    int id=msgget(IPC_PRIVATE,0666|IPC_CREAT);
    if(id<0) return 1;

    struct message m;
    m.type=1;
    strcpy(m.text,"Hello Message Queue");

    msgsnd(id,&m,strlen(m.text)+1,0);
    msgrcv(id,&m,sizeof(m.text),1,0);

    printf("%s\n",m.text);
    msgctl(id,IPC_RMID,NULL);

    return 0;
}
