参考[通过串口为 SPI Nor Flash 烧写镜像](https://github.com/axiangyushanhaijing/riscvpedia/wiki/%E5%AE%89%E8%A3%85%E9%95%9C%E5%83%8F%E5%88%B0-SPI-Nor-Flash#%E9%80%9A%E8%BF%87%E4%B8%B2%E5%8F%A3%E4%B8%BA-spi-nor-flash-%E7%83%A7%E5%86%99%E9%95%9C%E5%83%8F)

### 步骤 1：使用 cct 工具检查可用设备
### 步骤 2: 启动 Meles 到下载模式
### 步骤 3: 将镜像烧录软件下载到 SRAM
在此之前的工作均与[通过串口为 SPI Nor Flash 烧写镜像](https://github.com/axiangyushanhaijing/riscvpedia/wiki/%E5%AE%89%E8%A3%85%E9%95%9C%E5%83%8F%E5%88%B0-SPI-Nor-Flash#%E9%80%9A%E8%BF%87%E4%B8%B2%E5%8F%A3%E4%B8%BA-spi-nor-flash-%E7%83%A7%E5%86%99%E9%95%9C%E5%83%8F)相同，或者说基于此工作继续。

### 步骤4: 下载 zero 镜像文件到 SPI Nor Flash


![zero](https://github.com/user-attachments/assets/855c46ba-354a-4c6a-baa2-c91648c9ab0f)

### 步骤5：Meles 重新上电
Meles 重新上电后，Soc 将直接进入下载模式，蓝色 LED 熄灭。