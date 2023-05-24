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

```shell
┌──(kali㉿kali)-[~]
└─$ scp -P 4242 level2@192.168.64.3:/home/user/level2/level2 .
          _____       _       ______    _ _ 
         |  __ \     (_)     |  ____|  | | |
         | |__) |__ _ _ _ __ | |__ __ _| | |
         |  _  /  _` | | '_ \|  __/ _` | | |
         | | \ \ (_| | | | | | | | (_| | | |
         |_|  \_\__,_|_|_| |_|_|  \__,_|_|_|

                 Good luck & Have fun

  To start, ssh with level0/level0 on 192.168.64.3:4242
level2@192.168.64.3's password: 
level2                                                                                                   100% 5403     1.3MB/s   00:00  
```

