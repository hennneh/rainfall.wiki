# General Instructions

**Welcome to the rainfall wiki!**

Here you can find the writeups for each level. However we recommend reading through these general instructions first, as we're going to assume them understood in the following writeups. 

---

## scp

``scp`` copies files between hosts on a network. It uses ssh for data transfer, utilises the same authentication as well as providing the same security as a login session. [[1]](https://man7.org/linux/man-pages/man1/scp.1.html)

The syntax for copying a file from the remote machine to a directory on the host machine is `scp -P [Port] [Username]@[Remotehost]:[Path/Filename] [Destination]`. If you want the copy to be stored in the current working directory, just choose `.` as the destination. [[2]](http://mikiwiki.org/wiki/scp_(Shell-Befehl))

## Ghidra

**Ghidra** a powerful software reverse engineering suite of tools developed by NSA's Research Directorate, which allows us to decompile binaries and get access to their source code by doing so. [[3]](https://ghidra-sre.org/)

In order to keep this guide short and focused on the individual levels we're not going to dive deep into everything **Ghidra** is capable of. To get started, simply drag and drop your binary over, analyse it and you're already able to see the functions of your program. 

![ghidra-tutorial](https://github.com/hennneh/rainfall/assets/70098821/6f678e0d-eaf0-49f2-92bf-0974a64e0952)

## gdb

The Gnu Debugger ``gdb`` allows you to see what is going on inside another program while it executes -- or what another program was doing at the moment it crashed.