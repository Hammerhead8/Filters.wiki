# Usage
This library is intended to be used on its own, so it does not have a way to build it for your system. Instead, it can be placed in any desired directory and used from there. For example, in a Linux system it can be placed in /home/user/Filters and any project source files using it can be placed in the same directory.

The reason this isn't supported is because this library grew out of a simple need for a program to quickly calculate the transfer function of continuous-time filters without using tables.

To get the latest version, use `git clone https://github.com/Hammerhead8/Filters.git`. To update your local repository with the latest version use `git pull`.

# Compiling in Linux
Compiling is done the same as any other program using separate source files. Using g++ with the main source file being test.cpp, it can be compiled using `g++ test.cpp filters.cpp -o test`.

# Compiling in other Operating Systems
This library has only been tested in Debian 10, so there is presently no documentation on compiling in Windows or MacOS. Any information on usage in these systems would be much appreciated.