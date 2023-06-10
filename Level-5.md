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
┌──(kali㉿kali)-[~]
└─$ scp -P 4242 level5@192.168.64.3:/home/user/level5/level5 .
          _____       _       ______    _ _ 
         |  __ \     (_)     |  ____|  | | |
         | |__) |__ _ _ _ __ | |__ __ _| | |
         |  _  /  _` | | '_ \|  __/ _` | | |
         | | \ \ (_| | | | | | | | (_| | | |
         |_|  \_\__,_|_|_| |_|_|  \__,_|_|_|

                 Good luck & Have fun

  To start, ssh with level0/level0 on 192.168.64.3:4242
level5@192.168.64.3's password: 
level5                                                                                                                    100% 5385   869.0KB/s   00:00    
 
```

This is the decompile code:

```C
void o(void)
{
  system("/bin/sh");
                    /* WARNING: Subroutine does not return */
  _exit(1);
}

void n(void)
{
  char local_20c [520];
  
  fgets(local_20c,0x200,stdin);
  printf(local_20c);
                    /* WARNING: Subroutine does not return */
  exit(1);
}

void main(void)
{
  n();
  return;
}
```

