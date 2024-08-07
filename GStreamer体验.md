## 简介
GStreamer 是一个基于管道的多媒体框架，基于 GObject，以 C 语言写成。凭借 GStreamer，可以很容易地创建各种多媒体功能组件，包括简单的音频回放、音频和视频播放、录音、流媒体和音频编辑。基于流水线设计，可以创建诸如视频编辑器、流媒体广播和媒体播放器等等的很多多媒体应用。

## 下载安装
### 依赖安装
首先，需要安装相关的依赖：

`sudo apt install git build-essential libgstreamer* gstreamer1.0-tools`

### 源码下载
然后拉取相关源码仓库

`git clone https://gitlab.freedesktop.org/gstreamer/gst-docs`

### 编译
进入到 gst-docs/examples/tutorials 目录下，编译出 basic-tutorial-1 可执行程序
```

![basic-tutorial](https://github.com/user-attachments/assets/a3072b13-e748-469c-b6bf-cb90a6d54500)


cd gst-docs/examples/tutorials
gcc basic-tutorial-1.c -o basic-tutorial-1 `pkg-config --cflags --libs gstreamer-1.0`
```

### 执行
编译成功后会在当前目录下生成可执行程序，使用下面的命令运行即可看到效果：

`./basic-tutorial-1`


![basic-png](https://github.com/user-attachments/assets/eb11f6b4-7276-426f-a4e0-47459f2fce3a)
