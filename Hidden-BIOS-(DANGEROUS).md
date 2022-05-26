* Written by win1010525 on 01/19/2021
* Copyright (C) 2021 win1010525. All rights reserved.
# 警告：请不要随意修改隐藏BIOS中的内容！！！这可能会导致你的电脑损坏。如果你的电脑因为修改隐藏BIOS后无法开机，请查找你附近的联想服务站送修。（亲测保内免费维修）
## 说在前面
其实关于隐藏BIOS我知道的也不多，也不敢随便改，如有错误，还请大神们指出。不会的就不写了罢。。。太多了
## 进入方法：
![IMG_20210119_130620](https://user-images.githubusercontent.com/50404193/104993733-3b1b4280-5a5e-11eb-8916-a977c8b0d54c.jpg)
### 正确进入后的页面
![IMG_20210119_130705](https://user-images.githubusercontent.com/50404193/104994166-f9d76280-5a5e-11eb-9a8d-f742020c4835.jpg)
## Debug 调试菜单
Load Debug Defaults 加载调试默认设
如果真把BIOS搞坏了，敲这个按理说应该能清空隐藏BIOS设置  
（有可能坏到连隐藏BIOS都进不来了）    
Lock Battery 锁定电池，也就是联想官方客服所说的运输模式，原来就这  
注：只有插电才能开启，开启后拔掉电源，再强制关机，就进入运输模式了  
## Advanced 高级菜单
![IMG_20210119_130721](https://user-images.githubusercontent.com/50404193/104994877-4b342180-5a60-11eb-837f-769668561bfa.jpg)
隐藏bios大部分东西都在这里，联想官方也隐藏了不少选项（超频相关的还是提取bios吧，都隐藏了），最好不要修改。
### 我为了把选项拍全，BIOS设置并非默认设置！
### Boot Configuration 引导设置
![IMG_20210119_131044](https://user-images.githubusercontent.com/50404193/105040145-7472a300-5a9c-11eb-9270-e52963bece95.jpg)
Numlock 小键盘锁，这玩意对咱们内置键盘没用，开不开随便
### Peripheral Configuration 外围设置
![IMG_20210119_131055](https://user-images.githubusercontent.com/50404193/105042922-cf59c980-5a9f-11eb-90f1-8ef7ad235262.jpg)
Serial Port A 串行口A 默认Disabled  
Infrared Port 红外端口 默认Disabled  
我也不知道这是干啥的
### USB Configuration USB设置
![IMG_20210119_131111](https://user-images.githubusercontent.com/50404193/105042259-ff549d00-5a9e-11eb-9bd5-b0af894c9d89.jpg)
USB BIOS Support USB启动支持，在UEFI环境下（如Clover，OC）能够使用外接usb鼠标键盘和U盘启动  
USB Legacy SMI bit Clean 我不知道干啥的  
### Chipset Configuration 芯片组设置
![IMG_20210119_131121](https://user-images.githubusercontent.com/50404193/105044666-f44f3c00-5aa1-11eb-95bf-0e2c28f2d3d8.jpg)
Platform Trust Technology 英特尔平台可信技术，应该是TPM，win11必开  
引用百度知道：Intel Platform Trust Technology是一个证书存储和重点管理的平台，是英特尔平台可信技术，主要用于密钥管理（密钥的加密及存储）和安全认证服务，将安全信息存储于计算机硬件中。可以管理各种密钥，保证电脑安全  
### Debug Settings 调试设置
![IMG_20210119_131137](https://user-images.githubusercontent.com/50404193/105045867-565c7100-5aa3-11eb-9e04-f53d44e41163.jpg)
Kernel Debug Serial Port 内核调试串口  
Platform Debug Consent 平台调试同意，不知道干啥的  
#### Advanced Debug Settings 高级调试设置
![IMG_20210119_131146](https://user-images.githubusercontent.com/50404193/105046569-38dbd700-5aa4-11eb-96ed-d2d3023ae646.jpg)
都不知道干啥的，还请大神指教
### ACP| Table/Features Control ACPI表/功能控制
![IMG_20210119_131159](https://user-images.githubusercontent.com/50404193/170427435-1c91f2ac-da83-4b50-8e69-3207dc7f6dc0.jpg)
ACPI表相关
#### ACPI Settings ACPI 设置
![IMG_20210119_131202](https://user-images.githubusercontent.com/50404193/170427824-beaa1c22-7bf5-48da-8eea-3e441ccdd312.jpg)
### CPU Configuration CPU 设置
![IMG_20210119_131211](https://user-images.githubusercontent.com/50404193/170428072-b944d2d5-a65b-40f9-a6d1-10ecfd00b9a0.jpg)

