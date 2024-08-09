## 简介
SuperTuxKart 是一款 3D 开源街机赛车游戏，有各种角色、赛道和模式可供选择。

## 安装依赖
```
sudo apt-get install build-essential cmake libbluetooth-dev libsdl2-dev \
libcurl4-openssl-dev libenet-dev libfreetype6-dev libharfbuzz-dev \
libjpeg-dev libogg-dev libopenal-dev libpng-dev \
libssl-dev libvorbis-dev libmbedtls-dev pkg-config zlib1g-dev
```

## 编译
```
# clone and configure src 考虑网络原因，用gitee
git clone https://gitee.com/mirrors_supertuxkart/stk-code stk-code
svn co https://svn.code.sf.net/p/supertuxkart/code/stk-assets stk-assets

# go into the stk-code directory
cd stk-code

# create and enter the cmake_build directory
mkdir cmake_build
cd cmake_build

# run cmake to generate the makefile
cmake .. -DBUILD_RECORDER=off -DNO_SHADERC=on

# compile
make -j$(nproc)

```

需要大量时间，当前进度
![image](https://github.com/user-attachments/assets/b0612345-726e-4477-9413-448a372dd70b)

