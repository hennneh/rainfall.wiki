# General Instructions

**Welcome to the rainfall wiki!**

Here you can find the writeups for each level. However we recommend reading through these general instructions first, as we're going to assume them understood in the following writeups. 

---

## scp

``scp`` copies files between hosts on a network. It uses ssh for data transfer, utilises the same authentication as well as providing the same security as a login session. [[1]](https://man7.org/linux/man-pages/man1/scp.1.html)

The syntax for copying a file from the remote machine to the host machines current directory is `scp -P [Port] [Username]@[Remotehost]:[Path/Filename] [Destination]`. If you want the copy to be stored in the directory you are currently in, just choose `.` as destination. [[2]](http://mikiwiki.org/wiki/scp_(Shell-Befehl))

## Ghidra

