When we change to bonus0 user, we're greeted with:

```shell
RELRO           STACK CANARY      NX            PIE             RPATH      RUNPATH      FILE
No RELRO        No canary found   NX disabled   No PIE          No RPATH   No RUNPATH   /home/user/bonus0/bonus0
```

We find another SUID executable, this time owned by bonus1.

```shell
bonus0@RainFall:~$ ls -l
total 8
-rwsr-s---+ 1 bonus1 users 5566 Mar  6  2016 bonus0
```

When executing, it waits for input.

```shell
bonus0@RainFall:~$ ./bonus0 
 - 

```

Copying it over and decompiling.

```shell
┌──(kali㉿kali)-[~]
└─$ scp -P 4242 bonus0@192.168.184.128:/home/user/bonus0/bonus0 .
          _____       _       ______    _ _
         |  __ \     (_)     |  ____|  | | |
         | |__) |__ _ _ _ __ | |__ __ _| | |
         |  _  /  _` | | '_ \|  __/ _` | | |
         | | \ \ (_| | | | | | | | (_| | | |
         |_|  \_\__,_|_|_| |_|_|  \__,_|_|_|

                 Good luck & Have fun

  To start, ssh with level0/level0 on 192.168.184.128:4242
bonus0@192.168.184.128's password:
bonus0                                                                                                                                100% 5366   892.7KB/s   00:00
```

The decompiled code looks like this:

```C
void p(char *dest, char *s)
{
    undefined *puVar1;
    char *src;
    size_t nbyte;
    char *var_100ch;

    puts(s);
    read(0, &var_100ch, 0x1000);
    puVar1 = (undefined *)strchr(&var_100ch, 10);
    *puVar1 = 0;
    strncpy(dest, &var_100ch, 0x14);
    return;
}

void pp(char *dest)
{
    char cVar1;
    uint32_t uVar2;
    char *pcVar3;
    uint8_t uVar4;
    char *src;
    int32_t var_40h;
    int32_t var_34h;
    int32_t var_20h;

    uVar4 = 0;
    p((char *)&var_34h, (char *)data.080486a0);
    p((char *)&var_20h, (char *)data.080486a0);
    strcpy(dest, &var_34h);
    uVar2 = 0xffffffff;
    pcVar3 = dest;
    do {
        if (uVar2 == 0) break;
        uVar2 = uVar2 - 1;
        cVar1 = *pcVar3;
        pcVar3 = pcVar3 + (uint32_t)uVar4 * -2 + 1;
    } while (cVar1 != '\0');
    *(undefined2 *)(dest + (~uVar2 - 1)) = 0x20;
    strcat(dest, &var_20h);
    return;
}

undefined4 main(void)
{
    char acStack_3a [12];
    char *s;

    pp(acStack_3a);
    puts(acStack_3a);
    return 0;
}
```

There are three functions: ``main()``, ``p()`` and ``pp()``. The latter uses ``strcpy()`` which is vulnerable to buffer overflows.