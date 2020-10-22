**Windows**

Install _MSYS2/Cygwin_:

[https://www.msys2.org/#installation](https://www.msys2.org/#installation)

Open _MSYS2/Cygwin_ and execute following commands:

```
pacman -S make coreutils
git clone https://github.com/ARM9/bass.git
cd bass/bass
make
make install
```

**Unix/OSX**

```
git clone https://github.com/ARM9/bass.git
cd bass/bass
make
make install
```