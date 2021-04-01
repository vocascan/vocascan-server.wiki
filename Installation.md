# DEPRECATED

This guide will get you through the installation of your own Vocascan server

# Postgres
Before installing your own Vocascan server you have to setup Postgres, the database we will use in the background

|          | Linux                                                        | Windows                                                   | MacOs                                                    |
| -------- | ------------------------------------------------------------ | --------------------------------------------------------- | -------------------------------------------------------- |
| Postgres | Arch: ```sudo pacman -S postgres```<br />Ubuntu: ```sudo apt install postgresql postgresql-contrib```<br />Debian: ```apt-get install postgresql-12``` (should be preinstalled on Debian) | [Installer](https://www.postgresql.org/download/windows/) | [Installer](https://www.postgresql.org/download/macosx/) |

Now we have to setup our user and database

Login to the standart postgres user
```
sudo -i -u postgres
```
create a new superuser
```
[postgres@Laptop ~]$ createuser -P -s -e <<your_superuser_name>>
```
```
Enter password for new role: <<your_password>>
Enter it again: <<your_password>>
```

After that create a normal user that will interact with the server
```
[postgres@Laptop ~]$ createuser -P -S -D -R -e <<your_username>>
```


Create the database
```
[postgres@Laptop ~]$ createdb vocascan
```

At the end log out
```
[postgres@Laptop ~]$ exit
```
Your postgres database has been set up



# Building it yourself


Now we are ready to download it

```
git clone https://github.com/vocascan/vocascan-server.git
```

After that move into the directory and create a build directory and cd into it

```
cd vocascan-server
mkdir build && cd build
```
Now we install the dependencies with conan
```
conan profile new default --detect  # Generates default profile detecting GCC and sets old ABI
conan profile update settings.compiler.libcxx=libstdc++11 default  # Sets libcxx to C++11 ABI
conan install .. --build=missing
```
compile the project
```
cd ../
cmake -DCMAKE_C_COMPILER=/usr/bin/gcc -S . -B build
cmake --build build
```

Now the program is compiled

