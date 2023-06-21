When we change to level9 user, we're greeted with:

```shell
RELRO           STACK CANARY      NX            PIE             RPATH      RUNPATH      FILE
No RELRO        No canary found   NX disabled   No PIE          No RPATH   No RUNPATH   /home/user/level9/level9
```

We find another SUID executable, this time owned by bonus0.

```shell
level9@RainFall:~$ ls -l
total 8
-rwsr-s---+ 1 bonus0 users 6720 Mar  6  2016 level9
```

When executing, it doesn't take any input and doesn't seem to do anything.

```shell
level9@RainFall:~$ ./level9
level9@RainFall:~$
```

Copying it over and decompiling.

```shell
┌──(yuerino㉿yuerino-laptop)-[~/rainfall/level9]
└─$ scp -P 4242 level9@192.168.184.128:/home/user/level9/level9 .
          _____       _       ______    _ _
         |  __ \     (_)     |  ____|  | | |
         | |__) |__ _ _ _ __ | |__ __ _| | |
         |  _  /  _` | | '_ \|  __/ _` | | |
         | | \ \ (_| | | | | | | | (_| | | |
         |_|  \_\__,_|_|_| |_|_|  \__,_|_|_|

                 Good luck & Have fun

  To start, ssh with level0/level0 on 192.168.184.128:4242
level9@192.168.184.128's password:
level9                                                                                                                                100% 5366   892.7KB/s   00:00
```

