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

```shell
┌──(kali㉿kali)-[~]
└─$ scp -P 4242 level0@192.168.64.3:/home/user/level0/level0 .
          _____       _       ______    _ _ 
         |  __ \     (_)     |  ____|  | | |
         | |__) |__ _ _ _ __ | |__ __ _| | |
         |  _  /  _` | | '_ \|  __/ _` | | |
         | | \ \ (_| | | | | | | | (_| | | |
         |_|  \_\__,_|_|_| |_|_|  \__,_|_|_|

                 Good luck & Have fun

  To start, ssh with level0/level0 on 192.168.64.3:4242
level0@192.168.64.3's password: 
level0                                                                                                                    100%  730KB   6.6MB/s   00:00 
```
