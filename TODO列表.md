* ~~**hal_ds18b20.c**中部分函数使用宏定义代替~~
* ~~**hal_ds18b20.c**`halTemp`中等待初始化的`while`循环容易变成死循环，需要设置错误次数~~
* ~~**delay.c**关于定时器的设置还有待考虑，因为以后可能还要用到Timer_B，用于错误延时检测~~
* ~~对于高速晶体振荡器选择的操作是否要封装成函数，从**main.c**中分离出来~~
* ~~**hal_rf.c**中部分函数使用宏定义代替，~~`uint8 halRfReadStatusReg(uint8 addr)`和`uint8 halRfReadReg(uint8 addr)`不知道为什么要
* 测试程序编写，包括串口和OLED屏