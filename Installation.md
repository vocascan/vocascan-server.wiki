This guide will get you through the installation and setup of your own Vocascan server

# Building it yourself

First of all Vocascan-server needs some external libs as dependencies.

1. [http-parser](https://github.com/nodejs/http-parser) 
2. [Asio](https://github.com/chriskohlhoff/asio)
3. [Restinio](https://github.com/Stiffstream/restinio)

You need to install them to get Vocascan-server running

**http-parser**:
* Windows:
* Linux: 
    * Arch: `sudo pacman -S restinio`
    * Ubuntu: https://launchpad.net/ubuntu/+source/restinio
* MacOs:

In order to compile it you need cmake.
* Windows:
* Linux: 
    * Arch: `sudo pacman -S cmake`
    * Ubuntu: 
* MacOs:

***


Now we are ready to download it

```
git clone https://github.com/vocascan/vocascan-server.git
```

After that move into the directory and execute the following commands

```
cd vocascan-server
```
```
cmake -S . -B build
```
```
cmake --build build
```

Now the program is compiled. Move into the build directory and execute the binary

```
cd build
```
```
./vocascan-server
```
