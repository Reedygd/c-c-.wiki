1、在编译之前需先安装gcc编译器，gcc时c语言的编译工具。ubuntu 安装gcc 方法如下：

在终端输入：sudo apt install gcc

如果安装失败，根据提示信息输入：sudo apt-get update，然后在输入sudo apt install gcc

2、安装完gcc后，在终端执行如下命令即可将c代码编译成可执行的文件：

gcc -o 输出文件名 ***.c

-o ：输出文件的文件名

3、将c代码编译成动态链接库：

gcc -fPIC -shared myfunc.c -o libmyfunc.so

-c：表示只编译 (compile) 而不链接，输出目标文（ obj 文件）；
-o：表示输出文件的文件名；
-fPIC：PIC 指 Position Independent Code ， 生成适合在共享库中使用的与位置无关的代码。编译成共享库要求此选项。适用于动态链接并避免对全局偏移表大小的任何限制；

-share：生成一个共享对象，可以与其他对象链接以形成可执行文件；