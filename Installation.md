This guide will get you through the installation and setup of your own Vocascan server

# Building it yourself

First of all Vocascan-server needs some external libs as dependencies.

1. [http-parser](https://github.com/nodejs/http-parser) 
2. [Asio](https://github.com/chriskohlhoff/asio)
3. [Restinio](https://github.com/Stiffstream/restinio)

You need to install them to get Vocascan-server running


| Operating system | http-parser                                                  | Asio                                   | Restinio                                   |
| :--------------- | :----------------------------------------------------------- | :------------------------------------- | :----------------------------------------- |
| Linux            | Arch: ```sudo pacman -S http-parser```<br />Ubuntu: https://launchpad.net/ubuntu/+source/restinio | Arch: ```sudo pacman -S asio```<br />Ubuntu: | Arch: ```sudo pacman -S restinio```<br />Ubuntu: |
| Windows          |                                                              |                                        |                                            |
| MacOs            |                                                              |                                        |                                            |




In order to download and compile it you need to install git and cmake.
| Operating system | Git                                   | Cmake                                   |
| :--------------- | :------------------------------------ | --------------------------------------- |
| Linux            | Arch: ```sudo pacman -S git```<br />Ubuntu: | Arch: ```sudo pacman -S cmake```<br />Ubuntu: |
| Windows          |                                       |                                         |
| MacOs            |                                       |                                         |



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
