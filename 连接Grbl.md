_本维基旨在提供有关如何以各种方式连接到 grbl 的各种说明。请随时贡献更多最新或替代方法。_

# Grbl的引脚

**对于 Grbl v0.9 和 v1.1+ 默认版本:** (注意：Z 限位再 D12 上，主轴启用引脚使用 D11 上的硬件 PWM。) 

![Grbl Pin Diagram with Variable Spindle PWM](https://github.com/gnea/gnea-Media/blob/master/Grbl%20Help/Grbl_Pin_Diagram_v0.9+.png?raw=true)

**对于 Grbl v0.8 和 v0.9+ 禁用可变主轴，Z-limit 移动到 D11，主轴使能到 D12。这通常是为了向后兼容旧板。** 

**对于激光模式，使用的引脚与主轴（引脚 11）相同。**

首先，要将步进电机连接到 Grbl，您需要一些步进电机驱动器来为步进器供电并将驱动器输入连接到 Arduino 控制器引脚。有许多驱动程序可以做到这一点，可以完全预建、部分预建或完全 DIY。页面下方还有一些示例。步进驱动器需要将步进器使能引脚 (D8) 共享给它们各自的使能引脚，而方向和步进脉冲引脚 (D2-D7) 需要连接到驱动器上各自的引脚。只需确保您的所有驱动器和 Arduino 共享一个公共接地（星形接地与您的电机驱动器电源）。这就是您开始所需的全部内容。

之后，一旦您决定准备好或想要启用归位和/或硬限位，您需要将一个常开限位开关连接到每个限位引脚（D9、D10 和 D12）。归位和硬限位使用相同的开关。这些限位引脚已经通过内部上拉电阻保持在高电平，因此您要做的就是将它们接地。因此，当您关闭开关时，开关会将限位引脚拉到地。如果您想在轴的行程两端都有硬限位开关，只需将两个限位开关与轴限位销和接地平行连接即可。**确保在尝试执行归位循环之前安装了开关**，并确保采用良好的接线方法以最大限度地减少输入引脚上的外部电噪声。

在 Grbl v0.8 及更高版本中，有循环启动、进给保持和重置运行时命令的引脚输出，因此您可以在机器上拥有物理控制按钮。就像限位引脚一样，这些引脚通过内部上拉电阻保持高电平，因此您只需将一个常开开关连接到每个引脚并接地。再次确保您采用良好的接线方法，以最大限度地减少输入引脚上的外部电噪声。

如果您希望或需要主轴或冷却液控制，Grbl 将根据您发送给 Grbl 的 G 代码命令将这些输出引脚（D13、A3）切换为高电平或低电平。启用 v0.9+ 和可变主轴 PWM 后，D11 引脚将输出 0V 至 5V 的电压范围，具体取决于主轴速度 G 代码命令。在这种情况下，0V 表示主轴关闭。由于这些引脚的使用方式都取决于应用程序，因此我们将让您自行决定如何控制和使用这些引脚以用于您的机器。您还可以修改主轴和冷却液控制源文件以轻松更改它们的工作方式，然后通过 Arduino IDE 编译和上传修改后的 Grbl。

# 方法一：EasyDriver V4.4
_最后更新：Atrixium 于 2012-01-29。_

对于 3 轴机器来说，这是一个相当简单的界面。

每个 EasyDriver 的“步进信号地”连接在一起并连接到 Arduino 的 GND 引脚。不要将此与电机接地或 EasyDriver 上的任何其他接地连接混淆！ 
X、Y 和 Z 轴的“步进”引脚分别连接到数字引脚 2、3 和 4。
X、Y 和 Z 轴的“Dir”引脚分别连接到数字引脚 5、6 和 7。

## 资源  

![GRBL EasyDriver](http://dl.dropbox.com/u/54312401/grbl/GRBL%20EasyDriver_small.png)  
[Big Version](http://dl.dropbox.com/u/54312401/grbl/GRBL%20EasyDriver_big.png)  
[Fritzing File](http://dl.dropbox.com/u/54312401/grbl/GRBL%20EasyDriver.fz)  
[EasyDriver Website](http://www.schmalzhaus.com/EasyDriver/)  

# Method Two: grblshield
_Last Updated: 2012-02-21 by aldenhart._  

[grblshield](http://www.synthetos.com/wiki/index.php?title=Projects:grblShield) - plugs on to Arduino for 3 axes of motor control - up to 2.5 amps per winding. Drivers are thermally protected against overcurrent and are therefore extremely resistant to burnout or failure.
![grblshield v2](http://dl.dropbox.com/u/45988398/6251974637_3aea9c2e08_z.jpg)


***

# Method Three: stepper shield
_Last Updated: 2012-02-03 by edwardrford._

[buildlog.net arduino stepper shield](http://www.buildlog.net/blog/2011/08/stepper-driver-arduino-shield/) - pololu driver carrier arduino shield for 3 axes of motor control. Replaceable drivers in case of damage.
![stepper shield](http://buildlog.net/cnc_laser/store/images/stepper_shield.JPG)
[user guide](http://www.buildlog.net/cnc_laser/erp/get_doc.php?docNumber=A40008)

***

# Method Four : Arduino CNC Shield or Raspberry Pi CNC Board/Hat
_Last Updated: 2016-06-10 by Protoneer._

[Arduino CNC Shield](http://blog.protoneer.co.nz/arduino-cnc-shield/) - 3 independent axes and one clone axis.Uses Pololu Stepper Drivers with all GRBL pins exposed. GRBL 0.9 Compatible. RC filters on end stops and Probe pins.
![Arduino CNC Shield](http://blog.protoneer.co.nz/wp-content/uploads/2013/07/Arduino_CNC_Sheild_V310_Populated.jpg)

[Raspberry Pi CNC board/hat](http://wiki.protoneer.co.nz/Raspberry_Pi_CNC) - 3 independent axes + 1 clonable drive and with removable screw terminals.Uses Pololu Stepper Drivers with all GRBL pins exposed. GRBL 0.9 Compatible. RC filters on end stops and Probe pins.
![Raspberry Pi CNC board/hat](http://wiki.protoneer.co.nz/images/5/56/RPI-CNC-V258-Front.jpg)

***

# NOT SUPPORTED: H-bridge drivers.

_Some early work on supporting this can be found [here](http://ssecganesh.blogspot.de/2008/05/driving-stepper-motor-using-uln2003.html). It is out-dated and uses Grbl v0.7._

***

## Other Resources:
* **[DANK](http://dank.bengler.no/-/page/show/5473_connectinggrbl)** Last updated 2/2011.
* **[Connecting Grbl to an H-bridge Driver](https://github.com/grbl/grbl/wiki/H-Bridge-as-stepper-driver)**