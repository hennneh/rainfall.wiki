Check out the files present.

```shell
level0@RainFall:~$ ls -l
total 732
-rwsr-x---+ 1 level1 users 747441 Mar  6  2016 level0
```

There is one SUID binary owned by level1. Let's run it.

```shell
level0@RainFall:~$ ./level0
Segmentation fault (core dumped)
```

It segfaults. Let's inspect it a bit closer and decompile it.

