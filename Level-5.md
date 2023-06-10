When switching to user *level5* we're greeted with:

```shell
RELRO           STACK CANARY      NX            PIE             RPATH      RUNPATH      FILE
No RELRO        No canary found   NX disabled   No PIE          No RPATH   No RUNPATH   /home/user/level5/level5
```

There is another SUID binary:

```shell
level5@RainFall:~$ ls -l
total 8
-rwsr-s---+ 1 level6 users 5385 Mar  6  2016 level5
```

When running it, it takes input and prints it afterwards:

```shell
level5@RainFall:~$ ./level5
42
42
```

Let's copy it over and decompile:

```shell

```