When we change to bonus1 user, we're greeted with:

```shell
RELRO           STACK CANARY      NX            PIE             RPATH      RUNPATH      FILE
No RELRO        No canary found   NX disabled   No PIE          No RPATH   No RUNPATH   /home/user/bonus1/bonus1
```

We find another SUID executable, this time owned by bonus2.

```shell
bonus1@RainFall:~$ ls -l
total 8
-rwsr-s---+ 1 bonus2 users 5566 Mar  6  2016 bonus1
```

When executing, it segfault. And with arguments, it exists

```shell
bonus1@RainFall:~$ ./bonus1 
Segmentation fault (core dumped)
bonus1@RainFall:~$ ./bonus1 AAAA
```

Copying it over and decompiling.

```shell
┌──(kali㉿kali)-[~]
└─$ scp -P 4242 bonus1@192.168.184.128:/home/user/bonus1/bonus1 .
          _____       _       ______    _ _
         |  __ \     (_)     |  ____|  | | |
         | |__) |__ _ _ _ __ | |__ __ _| | |
         |  _  /  _` | | '_ \|  __/ _` | | |
         | | \ \ (_| | | | | | | | (_| | | |
         |_|  \_\__,_|_|_| |_|_|  \__,_|_|_|

                 Good luck & Have fun

  To start, ssh with level0/level0 on 192.168.184.128:4242
bonus1@192.168.184.128's password:
bonus1                                                                                                                                100% 5366   892.7KB/s   00:00
```

The decompiled code looks like this

```c
undefined4 main(undefined4 placeholder_0, char **envp, int32_t arg_ch)
{
    undefined4 uVar1;
    void *s2;
    size_t n;
    void *s1;
    int32_t iStack_14;
    unsigned long var_8h;
    
    iStack_14 = atoi(envp[1]);
    if (iStack_14 < 10) {
        memcpy(&n, envp[2], iStack_14 * 4);
        if (iStack_14 == 0x574f4c46) {
            execl("/bin/sh", data.08048580, 0);
        }
        uVar1 = 0;
    } else {
        uVar1 = 1;
    }
    return uVar1;
}
```