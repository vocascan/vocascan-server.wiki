This guide will get you through the installation of your own Vocascan server

# Building it yourself

First of all Vocascan-server needs some external libs as dependencies.

1. [http-parser](https://github.com/nodejs/http-parser) 
2. [Asio](https://github.com/chriskohlhoff/asio)
3. [Restinio](https://github.com/Stiffstream/restinio)

You need to install them to get Vocascan-server running


|             | Linux                                                        | Windows | MacOs |
| ----------- | ------------------------------------------------------------ | ------- | ----- |
| http-parser | Arch: ```sudo pacman -S http-parser```<br />Ubuntu: [package](https://launchpad.net/ubuntu/+source/restinio)<br />Debian: [package](https://packages.debian.org/source/oldstable/http-parser) |         |```brew install http-parser```(with Homebrew)       |
| Asio        | Arch: ```sudo pacman -S asio```<br />Ubuntu: ```sudo apt-get install -y libasio-dev```<br />Debian: [package](https://packages.debian.org/unstable/source/asio) |[Boost which includes Asio](https://www.boost.org/doc/libs/1_75_0/more/getting_started/windows.html)         |```brew install boost```(with Homebrew)       |
| Restinio    | Arch: ```sudo pacman -S restinio```<br />Ubuntu: [package](https://packages.ubuntu.com/source/groovy/restinio)<br />Debian: [package](https://packages.debian.org/search?keywords=restinio) |[self building required](https://stiffstream.com/en/docs/restinio/0.6/obtaining.html)         |[self building required](https://stiffstream.com/en/docs/restinio/0.6/obtaining.html)       |
| Openssl     | Arch: ```sudo pacman -S openssl```<br />Ubuntu: ```sudo apt-get install libssl-dev```<br />Debian: ```sudo apt-get install openssl``` |[packages](https://www.openssl.org/source/)         |```brew install openssl```(with Homebrew)      |

Notice. Some commands or packages can be wrong because I am not familiar with every operating system / distribution. Please correct me if there are any mistakes.





In order to download and compile it you need to install git and cmake.
|       | Linux                                                        | Windows | MacOs |
| ----- | ------------------------------------------------------------ | ------- | ----- |
| Git   | Arch: sudo pacman -S git<br />Ubuntu: ```sudo apt install git```<br />Debian: ```sudo apt install git```<br />For other Distros have a look at [this](https://git-scm.com/download/linux) |[Download](https://git-scm.com/downloads)         |```brew install git```(with Homebrew)<br />Or [Download](https://git-scm.com/downloads)       |
| Cmake | Arch: sudo pacman -S cmake<br />Ubuntu: ```sudo snap install cmake -classic```(with Snap)<br />Debian: ```sudo snap install cmake -classic```(with Snap) |[Download](https://cmake.org/download/)         |```brew install cmake```(with Homebrew)<br />Or [Download](https://cmake.org/download/)       |                                    |                                        |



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
