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

The decompiled code looks like this

```cpp
void N::N(int)(int32_t arg_8h, int32_t arg_ch)
{
    // N::N(int)
    *(code **)arg_8h = vtable.N.0;
    *(int32_t *)(arg_8h + 0x68) = arg_ch;
    return;
}

int32_t N::operator-(N&)(int32_t arg_8h, int32_t arg_ch)
{
    // N::operator-(N&)
    return *(int32_t *)(arg_8h + 0x68) - *(int32_t *)(arg_ch + 0x68);
}

int32_t fcn.0804873a(int32_t arg_8h, int32_t arg_ch)
{
    // N::operator+(N&)
    return *(int32_t *)(arg_ch + 0x68) + *(int32_t *)(arg_8h + 0x68);
}

void N::setAnnotation(char*)(void *s1, char *s)
{
    undefined4 uVar1;

    // N::setAnnotation(char*)
    uVar1 = strlen(s);
    memcpy((int32_t)s1 + 4, s, uVar1);
    return;
}

void main(char **argv, char **envp)
{
    void *s1;
    undefined4 *arg_8h;
    int32_t var_bp_4h;

    if ((int32_t)argv < 2) {
        _exit(1);
    }
    s1 = (void *)operator new(unsigned int)(0x6c);
    N::N(int)((int32_t)s1, 5);
    arg_8h = (undefined4 *)operator new(unsigned int)(0x6c);
    N::N(int)((int32_t)arg_8h, 6);
    N::setAnnotation(char*)(s1, envp[1]);
    (**(code **)*arg_8h)(arg_8h, s1);
    return;
}
```