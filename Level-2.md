There is another SUID binary that is owned by level3. 

```shell
level2@RainFall:~$ ls -l
total 8
-rwsr-s---+ 1 level3 users 5403 Mar  6  2016 level2
```

When running it, it prints the input.

```shell
level2@RainFall:~$ ./level2
42
42
```

Let's copy it over and decompile.

