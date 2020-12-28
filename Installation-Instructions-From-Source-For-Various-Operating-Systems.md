## KISS Linux

The Community library is required.

```shell
kiss b xwm
kiss i xwm
```

Note that removing the installed program from *source* is just as easy.

```shell
kiss r xwm
```

## Debian OS

Make sure that you have the required dependencies.

```shell
sudo apt install libxcb-keysyms1-dev
```

Clone the repository to a local working directory.

```shell
git clone https://github.com/mcpcpc/xwm
```

Compile and install the package.

```shell
cd xwm/
make
sudo make install
```

Note that removing the installed program from *source* is just as easy.

```shell
cd xwm/
sudo make uninstall
```
