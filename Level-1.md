We find another SUID executable, this time owned by level2.

```shell
level1@RainFall:~$ ls -l
total 8
-rwsr-s---+ 1 level2 users 5138 Mar  6  2016 level1
```

When running it, it takes input and does nothing.

```shell
level1@RainFall:~$ ./level1
42
```
Copying it over and decompiling.

