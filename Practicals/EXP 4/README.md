#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>

int main() {
    int fd, n;
    char buf[50];

    fd = open("test.txt",
              O_CREAT|O_WRONLY|O_TRUNC, 0644);
    if(fd < 0) return 1;

    write(fd, "Hello OS", 8);
    close(fd);

    fd = open("test.txt", O_RDONLY);
    if(fd < 0) return 1;

    n = read(fd, buf, 49);
    if(n > 0) {
        buf[n] = '\0';
        printf("%s\n", buf);
    }

    close(fd);
    return 0;
}
