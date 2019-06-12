![logo](./Image/logo.jpg)

## 烧录Webduino固件 

#### Bin目录介绍：

|FileName              |Function                                                    |
|----------------------|------------------------------------------------------------|
|bit_beta.bin          |BPI-BIT板的0.1.09_0401b版本固件                              |
|boot_app0.bin         |Espressif-WROOM-32主核心驱动                                 |
|partitions.bin        |BPI-BIT的Webduino固件分区表文件                              |
|bootloader_dio_40m.bin|Espressif-WROOM-32的bootloader(适用于速度为40MHz的DIO烧录模式)|

#### Windows系统下烧录BPI-BIT

- ###### ESP FLASH DOWNLOAD TOOL

1. 双击打开`ESPFlashDownloadTool_v3.6.4.exe`选择`ESP32 DownloadTool`启动

![Step 1](./Image/burning_webduino_firmware_step_1.png)

2. 勾选四行选择框，分别在靠后一列的框内填入后面四个地址`0x1000`、`0x8000`、`0xe000`、`0x10000`，然后按照下面的对应关系分别选择对应文件：

![Step 2](./Image/burning_webduino_firmware_step_2.png)

|       Filename         | Address |
| ---------------------- |---------|
| bootloader_dio_40m.bin | 0x1000  |
| partitions.bin         | 0x8000  |
| boot_app0.bin          | 0xe000  |
| bit_beta.bin           | 0x10000 |

3. 验证烧录相关设置：

|    Option   |        |
|-------------|--------|
| CrystalFreq | 40M    |
| SPI SPEED   | 40M    |
| FLASH SIZE  | 32Mbit |
| COM         | COMx   |
| BAUD        | 921600 |
> 其中`COMx`为您系统对板子分配的串口号

4. 点击`START`开始烧录，待上边的状态指示显示`Finish`后，**按住A键然后按背面的复位键，等待蜂鸣器发出声音，再放开两个按键**

5. 详情可参考下面图例：

![Step 3](./Image/burning_webduino_firmware_step_3.png)

- ###### Auto Flash工具

> 建议先运行`AutoErase.exe`工具清除bit板内存，再烧录新固件

1. `AutoErase.exe`双击运行该脚本，会自动选择最新接入串口(烧录前可以重新连接bit板与电脑)，脚本会自动清除bit板的内存
清除完成：

![Auto Flash 1](./Image/flash2.png)

2. `AutoFlashWebduinoBin.exe`双击运行该脚本会自动选择最新接入的串口，烧录同目录下面的相对应的固件文件,一共四个文件分别为如下名字：
`bootloader_dio_40m.bin`,`partitions.bin`,`boot_app0.bin`,`webduino.bin`
烧录结束脚本会自动重启板子。
烧录完成：

![Auto Flash 2](./Image/flash1.png)

3. 使用过AutoFlash脚本后，需要按住`按键A`然后按`Rst按键`，然后先放开`Rst按键`等待蜂鸣器`滴答滴答答答答答答`之后再放开`按键A`，然后等待板子启动，会以跑马灯形式在LED面板上亮起`bitxxxx`，之后就可以开始使用bit板了。

#### Linux系统下烧录BPI-BIT

待补充
