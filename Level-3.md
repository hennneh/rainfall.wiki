When we change to level3 user, we're greeted with:

```shell
RELRO           STACK CANARY      NX            PIE             RPATH      RUNPATH      FILE
No RELRO        No canary found   NX disabled   No PIE          No RPATH   No RUNPATH   /home/user/level3/level3
```

We find another SUID executable, this time owned by level4.

```shell
level3@RainFall:~$ ls -l
total 8
-rwsr-s---+ 1 level4 users 5366 Mar  6  2016 level3
```

When running it, it takes input and print the input.

```shell
level3@RainFall:~$ ./level3
42
42
```
Copying it over and decompiling.

```shell
┌──(yuerino㉿yuerino-laptop)-[~/rainfall/level3]
└─$ scp -P 4242 level3@192.168.184.128:/home/user/level3/level3 .
          _____       _       ______    _ _
         |  __ \     (_)     |  ____|  | | |
         | |__) |__ _ _ _ __ | |__ __ _| | |
         |  _  /  _` | | '_ \|  __/ _` | | |
         | | \ \ (_| | | | | | | | (_| | | |
         |_|  \_\__,_|_|_| |_|_|  \__,_|_|_|

                 Good luck & Have fun

  To start, ssh with level0/level0 on 192.168.184.128:4242
level3@192.168.184.128's password:
level3                                                                                                                                100% 5366   892.7KB/s   00:00
```

The decompiled code looks like this:

```C
void v(void)
{
    char *format;

    fgets(&format, 0x200, _stdin);
    printf(&format);
    if (_m == 0x40) {
        fwrite("Wait what?!\n", 1, 0xc, _stdout);
        system("/bin/sh");
    }
    return;
}

void main(void)
{
    v();
    return;
}
```
