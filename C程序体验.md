## C/C++体验

#### 当前环境

| time     | name   | version   |
| -------------- | ---------- | ---------- |
| 2024-08-11  | revyos    | 5.10.113      |
| 2024-08-11  |   gcc    |  13.2.0     |
| 2024-08-11  |    g++   |  13.2.0 |

#### 编译一个“Hello world”

#### 安装gcc/g++

```text
sudo apt update
sudo apt install gcc
sudo apt install g++
```

![img](https://pic1.zhimg.com/80/v2-4c35ea33082686026eaaae721dbb219c_720w.webp)

#### 测试一段c代码

```text
#include <stdio.h>

int main()
{
        printf("hello, world\n");
        return 0;
}
```

#### 编译执行

```text
gcc -g hello.c -o hello
./hello
```

![img](https://pic1.zhimg.com/80/v2-f43b315c8acedd1a3dc8af1c0315a998_720w.webp)

#### 测试C++代码

#### hello.cpp

```text
#include <iostream>
using namespace std;

int main()
{
    cout << "Hello, World!\n";
    return 0;
}
```

#### 编译执行

```text
g++ -g hello.cpp -o hello
./hello 
```

![img](https://pic3.zhimg.com/80/v2-8be144225c0835687c70e7889333a05a_720w.webp)