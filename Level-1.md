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

```shell
┌──(kali㉿kali)-[~]
└─$ scp -P 4242 level1@192.168.64.3:/home/user/level1/level1 .
          _____       _       ______    _ _ 
         |  __ \     (_)     |  ____|  | | |
         | |__) |__ _ _ _ __ | |__ __ _| | |
         |  _  /  _` | | '_ \|  __/ _` | | |
         | | \ \ (_| | | | | | | | (_| | | |
         |_|  \_\__,_|_|_| |_|_|  \__,_|_|_|

                 Good luck & Have fun

  To start, ssh with level0/level0 on 192.168.64.3:4242
level1@192.168.64.3's password: 
level1                                                                                                                    100% 5138   847.7KB/s   00:00 
```

<img width="1440" alt="Screenshot 2023-05-24 at 18 20 39" src="https://github.com/hennneh/rainfall/assets/70098821/d9ed5534-2277-467c-97f8-49e56f535114">

The decompiled code looks like this:

```C
void main(void)
{
    undefined auStack80 [76];
    
    gets(auStack80);
    return;
}

void run(void)
{
    fwrite("Good... Wait what?\n", 1, 0x13, _stdout);
    system("/bin/sh");
    return;
}
```

The ``gets`` function has a security vulnerability that lets us overflow the buffer. This allows us to overwrite the ``ret`` with the ``run`` function.

