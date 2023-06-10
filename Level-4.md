When we change to level4 user, we're greeted with:

```shell
RELRO           STACK CANARY      NX            PIE             RPATH      RUNPATH      FILE
No RELRO        No canary found   NX disabled   No PIE          No RPATH   No RUNPATH   /home/user/level4/level4
```

We find another SUID executable, this time owned by level5.

```shell
level4@RainFall:~$ ls -l
total 8
-rwsr-s---+ 1 level5 users 5366 Mar  6  2016 level4
```

When running it, it takes input and print the input.

```shell
level3@RainFall:~$ ./level4
42
42
```
Copying it over and decompiling.

```shell
┌──(yuerino㉿yuerino-laptop)-[~/rainfall/level3]
└─$ scp -P 4242 level4@192.168.184.128:/home/user/level4/level4 .
          _____       _       ______    _ _
         |  __ \     (_)     |  ____|  | | |
         | |__) |__ _ _ _ __ | |__ __ _| | |
         |  _  /  _` | | '_ \|  __/ _` | | |
         | | \ \ (_| | | | | | | | (_| | | |
         |_|  \_\__,_|_|_| |_|_|  \__,_|_|_|

                 Good luck & Have fun

  To start, ssh with level0/level0 on 192.168.184.128:4242
level4@192.168.184.128's password:
level4                                                                                                                                100% 5366   892.7KB/s   00:00
```

The decompiled code looks like this:

```C
void p(char *param_1)
{
  printf(param_1);
  return;
}

void n(void)
{
  char local_20c [520];
  
  fgets(local_20c,0x200,stdin);
  p(local_20c);
  if (m == 0x1025544) {
    system("/bin/cat /home/user/level5/.pass");
  }
  return;
}

void main(void)
{
  n();
  return;
}
```

